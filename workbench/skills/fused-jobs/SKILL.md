---
name: fused-jobs
description: List, inspect, tail logs of and cancel Fused batch jobs with `fused job` (fused 2.10.1+) or `fused.api.get_jobs` / `fused.api.job_cancel`. Use when a batch run, `fused.h3.partition` or an engine="small"/"large" launch left jobs queued or running, before relaunching a batch job, when retiring a dataset, or when asked what jobs are pending or why a job is stuck.
---

# Fused batch jobs

A batch job is one launch on a batch instance (`engine="small"`, `"medium"`, `"large"`, ...). A fan-out such as `fused.h3.partition` with a `partition_by` dict launches one job per combination. Jobs over the team's batch quota wait as `Pending` and start on their own, so a forgotten fan-out keeps occupying the queue until its jobs are cancelled.

**Before relaunching a batch job, cancel the previous launch.** A relaunch does not replace the first one: both keep running or queued.

## Statuses

| Status | Meaning |
|---|---|
| `Pending`, `Starting`, `In_Progress` | Live: queued, starting or running. These can be cancelled. |
| `Done`, `Failed`, `Canceled` | Terminal: finished, nothing left to cancel. |

## CLI (fused 2.10.1+)

The jobs commands are the top-level `fused job` group, not `fused workbench job`. Run `fused job --help` once; `No such command 'job'` means fused is older than 2.10.1, so use the SDK route below.

```bash
fused job list --status Pending                       # newest first, 25 rows by default
fused job list --status Pending --status In_Progress --all
fused job list --name my-ingest- --match startsWith --since 7d
fused job status <job_id>                             # status, task progress, logs URL
fused job logs <job_id>                               # print the logs
fused job logs <job_id> --follow --timeout 300        # tail until the job finishes
fused job cancel <job_id> --yes                       # --yes skips the confirmation prompt
fused job metrics <job_id> [<job_id> ...]             # CPU, memory, disk summary
```

`list` flags:

| Flag | Does |
|---|---|
| `--status` | Repeat to match any of several: `Pending`, `Starting`, `In_Progress`, `Done`, `Failed`, `Canceled`. |
| `--name` | Name pattern, case-insensitive, no wildcards. Repeat for several. `--match` sets how it compares: `contains` (default), `startsWith`, `endsWith`, `equals`, `notContains`. |
| `--since`, `--until` | A date, an ISO 8601 time (UTC unless it has an offset) or a duration back from now such as `24h`, `7d`. A date alone in `--until` includes the whole day. |
| `-n`, `--limit` | Maximum rows (default 25). `--all` lists every match. |
| `--sort`, `--asc` | Sort field (`creation_date` default, `name`, `job_status`, `owner`, `instance_type`) and ascending order. |

`cancel` takes one job id. To cancel many, use the SDK loop below.

## SDK (older installs, or scripting)

```python
import fused

jobs = fused.api.get_jobs(
    n=None,                       # every matching job
    status=["Pending"],           # filtered on the server; a list matches any
    per_request=1000,             # the default 25 per page is slow on thousands of jobs
)
for job in jobs.jobs:             # iterate .jobs; iterating Jobs itself yields pydantic field tuples
    print(job.id, job.name, job.job_status)
```

`get_jobs` also takes `name=` (a string or list) with `name_match=`, `created_after=` / `created_before=`, `sort_by=` and `sort_desc=`, the same as the CLI flags. Other single-job calls: `fused.api.job_get_status(job_id)`, `fused.api.job_get_logs(job_id)`, `fused.api.job_tail_logs(job_id, timeout=...)` and `fused.api.job_cancel(job_id)`.

### Cancel many jobs

Cancelling is safe to repeat: a job already cancelled drops out of the `Pending` filter, so a re-run picks up where the last one stopped. A few cancels can fail with a transient 500 under heavy concurrency, so collect failures and retry them once.

```python
import fused

def cancel_all(statuses=("Pending", "Starting", "In_Progress"), name=None):
    failed = []
    for job in fused.api.get_jobs(
        n=None, status=list(statuses), name=name, per_request=1000
    ).jobs:
        try:
            fused.api.job_cancel(job.id)
        except Exception:
            failed.append(job.id)
    for job_id in failed:          # one retry pass
        try:
            fused.api.job_cancel(job_id)
        except Exception as e:
            print("still failing:", job_id, e)
    return len(failed)
```

Run it from a script or notebook where possible. Inside a realtime UDF a long loop hits the 120 s limit; re-running it resumes safely.

Check the result with `fused job list --status Pending --status In_Progress`, which should print nothing.

## Related skills

- `fused-h3`: `partition` and `index` launch batch jobs; its "Retire a dataset" checklist uses this skill.
- `fused-workbench-cli`: the `fused workbench ...` commands; jobs are not under that group.
