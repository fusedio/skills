# JSON UI component schemas

## ai-chat

AI chat for connected UDFs.

~~~json
{
  "type": "object",
  "properties": {
    "title": {
      "description": "Optional title displayed beside the chat surface",
      "type": "string"
    },
    "description": {
      "description": "Optional helper text displayed beside the chat surface",
      "type": "string"
    },
    "systemPromptExtra": {
      "description": "Optional additional system prompt appended to the AI chat instructions",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"height: 500px; border-radius: 8px\")",
      "type": "string"
    }
  },
  "description": "Always-on AI chat for asking questions about UDFs connected to this JSON UI node.\n\n## Example\n\n```json\n{\n  \"type\": \"ai-chat\",\n  \"props\": {\n    \"title\": \"Ask about this data\"\n  }\n}\n```"
}
~~~

## analytics

Zonal statistics of fused.catalog imagery over polygons from an upstream node, shown on a map, a table and a chart

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "description": "DuckDB SQL that returns the polygons, with {{udf_name}} and $param placeholders, e.g. \"SELECT * FROM {{fields}}\". Without sql or url the widget reads the node connected to it by an edge (the most recently connected one when there are several). A GeoParquet or GeoDataFrame geometry column, WKB, WKT or GeoJSON text all work. Polygons are read in EPSG:4326.",
      "type": "string"
    },
    "url": {
      "description": "URL of a GeoJSON FeatureCollection to read the polygons from, when there is no sql.",
      "type": "string"
    },
    "labelColumn": {
      "description": "Column whose value names each polygon in the chart, table and map tooltip. Defaults to a name or id column, else the row number (#1, #2, ...). Downloads always keep every input column and add zone_id, the input row number.",
      "type": "string"
    },
    "collections": {
      "description": "fused.catalog imagery collections to compute statistics over, by id (e.g. [\"hls2-s30\", \"sentinel-1-rtc\"]). Defaults to [\"hls2-s30\"].",
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "bands": {
      "description": "Bands per collection, e.g. { \"hls2-s30\": [\"red\", \"nir\"] }. Defaults to the bands of the collection's first visual (true colour for optical imagery).",
      "type": "object",
      "propertyNames": {
        "type": "string"
      },
      "additionalProperties": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    },
    "stats": {
      "description": "Statistics per band, by collection (e.g. { \"hls2-s30\": [\"mean\", \"std\"], \"usda-cdl\": [\"mode\"] }) or one list for every collection, which gives mode and counts only to datasets of class codes: mean, std, min, max, mode (the most frequent value) and counts (the pixels of each value). Bands of class codes such as land cover count each class; value bands such as reflectance count bins (see bins), so counts is a histogram and mode the fullest bin. A dataset whose picked bands all hold class codes takes mode, counts, min and max, and composites with the latest pixel of each period rather than a median or mean. A collection left out, or whose list none of its statistics fit, gets mode and counts for class codes and mean and std otherwise.",
      "anyOf": [
        {
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "mean",
              "std",
              "min",
              "max",
              "mode",
              "counts"
            ]
          }
        },
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {
            "type": "array",
            "items": {
              "type": "string",
              "enum": [
                "mean",
                "std",
                "min",
                "max",
                "mode",
                "counts"
              ]
            }
          }
        }
      ]
    },
    "bins": {
      "description": "Most bins per collection and value band for mode and counts, e.g. { \"hls2-s30\": { \"red\": 20 } }; defaults to 20. The bins are equal and the same for every polygon and date: their width is the smallest power of two in stored units that fits all the values (shown in the catalog units), with edges at multiples of it from zero, so there can be fewer bins. A binned band counts values at or beyond \u00b12^1023 under Infinity or -Infinity, and NaN under NaN, outside the bins. A band with no more distinct finite values than bins counts each value.",
      "type": "object",
      "propertyNames": {
        "type": "string"
      },
      "additionalProperties": {
        "type": "object",
        "propertyNames": {
          "type": "string"
        },
        "additionalProperties": {
          "type": "integer",
          "minimum": 2,
          "maximum": 10000
        }
      }
    },
    "time": {
      "description": "Date range \"start/end\" for time series collections, NAIP and yearly products, or \"3m\", \"12m\" or \"ytd\" for the last 3 months, the last 12 months or the year to date, counted from the day the widget opens. Defaults to the last 90 days, or to all of 2022 when NAIP is picked. NAIP, whose places are each flown every few years on their own dates, gives one value per year in these dates, from the latest pixels of the year. A yearly product (one map a year, such as CDL) gives one value per year for every year the dates touch, and every year it has when no time series is picked and the dates are a \"3m\", \"12m\" or \"ytd\" preset. Any other dataset that is no time series reads every date it has. A date that is not a real day, a start after the end, or dates wholly outside what every time series dataset, NAIP and yearly product (in whole years) cover block Run with a message saying so (the last one names the dates a dataset has).",
      "type": "string"
    },
    "composite": {
      "description": "How scenes are grouped before the statistics: \"none\" (each scene), \"day\", \"weekly\", \"biweekly\", \"month\", \"year\" or \"all\". Defaults to \"weekly\".",
      "type": "string",
      "enum": [
        "none",
        "day",
        "weekly",
        "biweekly",
        "month",
        "year",
        "all"
      ]
    },
    "reducer": {
      "description": "How each period's scenes are combined. Defaults to \"median\".",
      "type": "string",
      "enum": [
        "median",
        "mean",
        "min",
        "max",
        "first",
        "last"
      ]
    },
    "maskClouds": {
      "description": "Leave out cloud and cloud shadow pixels of collections with a cloud mask. Defaults to true.",
      "type": "boolean"
    },
    "maxCloudPct": {
      "description": "Skip a scene whose cloud cover inside a polygon is above this percentage, for collections with a cloud mask. Needs maskClouds. Defaults to 100.",
      "type": "number",
      "minimum": 0,
      "maximum": 100
    },
    "input": {
      "description": "Name of the connected node (or published SQL source) to read the polygons from when several are connected. Defaults to the most recently connected one. Ignored when sql or url is set.",
      "type": "string"
    },
    "view": {
      "description": "What the widget shows next to its settings: \"map\" (polygons coloured by the picked statistic), \"table\" or \"chart\". Defaults to \"map\".",
      "type": "string",
      "enum": [
        "map",
        "table",
        "chart"
      ]
    },
    "metric": {
      "description": "The statistic the map, table and chart show once results are in, e.g. { \"collection\": \"hls2-s30\", \"band\": \"nir\", \"stat\": \"mean\" }, or { \"collection\": \"usda-cdl\", \"band\": \"cropland\", \"stat\": \"counts\", \"class\": 1 } for the pixels of one class. Defaults to the first band and statistic of the first dataset, and for counts its first class.",
      "type": "object",
      "properties": {
        "collection": {
          "type": "string"
        },
        "band": {
          "type": "string"
        },
        "stat": {
          "type": "string",
          "enum": [
            "mean",
            "std",
            "min",
            "max",
            "mode",
            "counts"
          ]
        },
        "class": {
          "type": "number"
        }
      },
      "required": [
        "collection",
        "band",
        "stat"
      ]
    },
    "basemap": {
      "description": "Mapbox style URL of the map's basemap. Defaults to the light or dark style of the app theme.",
      "type": "string"
    },
    "centerLng": {
      "description": "Map centre longitude. With centerLat set, the map shows centerLng, centerLat and zoom and does not fit the polygons; without them it fits the polygons whenever they change.",
      "type": "number"
    },
    "centerLat": {
      "description": "Map centre latitude. With centerLng set, the map shows centerLng, centerLat and zoom and does not fit the polygons; without them it fits the polygons whenever they change.",
      "type": "number"
    },
    "zoom": {
      "description": "Map zoom with centerLng and centerLat. Defaults to 2.",
      "type": "number",
      "minimum": 0,
      "maximum": 22
    },
    "legendPosition": {
      "description": "Corner of the map the colour legend sits in: \"top-left\", \"top-right\", \"bottom-left\" or \"bottom-right\". Defaults to \"bottom-right\".",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "style": {
      "description": "CSS string for the outer element.",
      "type": "string"
    }
  },
  "description": "Analytics over polygons. Zonal statistics: for each polygon of the node connected to it (a GeoJSON file, GeoParquet, a UDF returning a GeoDataFrame or a widget publishing a SQL source; or the sql or url when set), and each picked fused.catalog imagery dataset, the reader computes the mean, standard deviation, min and max of the chosen bands over the polygon's pixels for every date or composite period, with clouds masked, and for bands of class codes (land cover, crop types) the mode and the pixel count of each class. Settings sit in rows that open one at a time: datasets with their bands (true colour bands by default), statistics (mean and standard deviation for value bands and mode and counts for class bands by default), dates, composite and a cloud cover limit. Values are scaled to the units the catalog lists (reflectance for HLS and Landsat). Results show as a map coloured by the picked statistic and date (by class colour for a mode, with the classes in the legend) (with a place search, Fit to polygons under the zoom buttons, flying there as a fused-map does, and the colour scale in a legend that its button opens and closes, in the legendPosition corner), with a time bar under it when there are several dates (play, previous and next, the date with its median and how many polygons it covers, and a small chart of the median, the middle 50% and the picked polygons over time that a click moves to a date; for a mode, the date's most common class and each picked polygon's class as a step; the map opens on the latest date covering nearly as many polygons as the best one), a table, and a chart of the median and middle 50% of all polygons over time with up to 5 picked polygons (click them on the map or in the table); for a mode the chart steps each picked polygon between rows named by class, with no median. Downloads (CSV, or GeoParquet with geometry) keep every input column and add zone_id, the input row number, with a row per polygon and date. Multi-part polygons are skipped; a single-part MultiPolygon is read as its polygon. Up to 4096 polygons go in one request and more are sent in batches. Below Run, the settings show the code: a UDF that computes the same statistics with fused.catalog.imagery(output=\"stats\"), one call per dataset (in batches above 4096 polygons), reading the polygons from the same node, URL or SQL with its $params filled in, ready to copy; a source another widget publishes has no code. On the viewer's own canvas every change to the settings, the view, the picked statistic, the basemap and the map camera (once a pan, zoom or search settles; Fit to polygons removes it) is written into these props, and a value typed into these props wins over a change not yet written, so the widget opens the same way after a reload; elsewhere (a shared view, someone else's canvas) changes last for the session only. Results are not saved: Run computes them again.\n\n## Example\n\n```json\n{ \"type\": \"analytics\", \"props\": { \"sql\": \"SELECT * FROM {{fields}}\", \"collections\": [\"hls2-s30\", \"sentinel-1-rtc\"], \"bands\": { \"hls2-s30\": [\"red\", \"nir\"] }, \"stats\": [\"mean\"], \"time\": \"2025-04-01/2025-09-30\", \"composite\": \"month\", \"view\": \"chart\", \"metric\": { \"collection\": \"hls2-s30\", \"band\": \"nir\", \"stat\": \"mean\" }, \"centerLng\": -121.75, \"centerLat\": 38.55, \"zoom\": 12, \"style\": \"height: 640px\" } }\n```"
}
~~~

## bar-chart

Bar chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'label' and 'value' columns."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "barColor": {
      "default": "#E8FF59",
      "description": "Bar fill color. Default is Fused lime yellow (#E8FF59).",
      "type": "string"
    },
    "barOpacity": {
      "default": 1,
      "description": "Bar fill opacity from 0 (transparent) to 1 (solid).",
      "type": "number"
    },
    "barRadius": {
      "default": 4,
      "description": "Corner radius of bars in pixels. 0 for sharp corners.",
      "type": "number"
    },
    "hoverColor": {
      "description": "Bar fill color on hover. If omitted, no hover highlight is shown.",
      "type": "string"
    },
    "showGrid": {
      "default": false,
      "description": "Show subtle horizontal grid lines behind bars.",
      "type": "boolean"
    },
    "rotateLabels": {
      "default": true,
      "description": "Rotate x-axis labels -45 degrees. Useful for long category names.",
      "type": "boolean"
    },
    "horizontal": {
      "default": false,
      "description": "If true, renders horizontal bars (categories on y-axis, values on x-axis). Good for ranked lists.",
      "type": "boolean"
    },
    "showValues": {
      "default": false,
      "description": "Show the numeric value label on each bar.",
      "type": "boolean"
    },
    "xAxisFontSize": {
      "default": 11,
      "description": "Font size for x-axis labels in pixels.",
      "type": "number"
    },
    "yAxisFontSize": {
      "default": 11,
      "description": "Font size for y-axis labels in pixels.",
      "type": "number"
    },
    "bottomMargin": {
      "description": "Bottom margin in pixels. Overrides the auto-calculated value from rotateLabels. Useful when labels are clipped.",
      "type": "number"
    },
    "beginAtZero": {
      "default": true,
      "description": "Force the value axis to start at 0.",
      "type": "boolean"
    },
    "animationMs": {
      "default": 300,
      "description": "Bar animation duration in milliseconds. 0 disables animation. Default 300ms, and animation only runs when data changes.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 8px; background-color: #1a1a1a\")",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A bar chart powered by DuckDB SQL queries against UDF outputs. Query must return 'label' and 'value' columns. Uses {{udf_name}} placeholders to reference UDF DataFrames.\n\n## Example\n\n```json\n{\n  \"type\": \"bar-chart\",\n  \"props\": {\n    \"sql\": \"SELECT neighborhood AS label, COUNT(*) AS value FROM {{listings}} GROUP BY 1 ORDER BY 2 DESC LIMIT 10\",\n    \"title\": \"Listings by Neighborhood\"\n  }\n}\n```\n\n## Example \u2014 horizontal\n\n```json\n{\n  \"type\": \"bar-chart\",\n  \"props\": {\n    \"sql\": \"SELECT city AS label, population AS value FROM {{cities}} ORDER BY 2 DESC\",\n    \"horizontal\": true,\n    \"showValues\": true\n  }\n}\n```"
}
~~~

## button

Clickable button with optional param broadcast.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "default": "Button",
      "type": "string"
    },
    "variant": {
      "default": "default",
      "type": "string",
      "enum": [
        "default",
        "destructive",
        "outline",
        "secondary",
        "ghost",
        "link"
      ]
    },
    "size": {
      "default": "default",
      "type": "string",
      "enum": [
        "default",
        "sm",
        "lg"
      ]
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "param": {
      "description": "Canvas parameter name to sync click count with. Each click increments the count.",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    },
    "centered": {
      "default": false,
      "description": "If true, centers the button within the node.",
      "type": "boolean"
    }
  },
  "description": "A clickable button for triggering actions. If `param` is provided, broadcasts a click signal to that canvas parameter.\n\n## Example\n\n```json\n{\n  \"type\": \"button\",\n  \"props\": {\n    \"label\": \"Submit\",\n    \"variant\": \"default\",\n    \"param\": \"submit_count\"\n  }\n}\n```"
}
~~~

## camera-input

Camera input that stores captured photos as data URLs.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the camera input",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. Captured images are stored as data URL strings.",
      "type": "string"
    },
    "defaultValue": {
      "default": "",
      "type": "string"
    },
    "facingMode": {
      "default": "environment",
      "type": "string",
      "enum": [
        "user",
        "environment"
      ]
    },
    "imageFormat": {
      "default": "jpeg",
      "type": "string",
      "enum": [
        "png",
        "jpeg",
        "webp"
      ]
    },
    "quality": {
      "default": 0.92,
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "startLabel": {
      "default": "Start camera",
      "type": "string"
    },
    "buttonLabel": {
      "default": "Capture photo",
      "type": "string"
    },
    "sendPhotoLabel": {
      "default": "Send photo",
      "type": "string"
    },
    "retakeLabel": {
      "default": "Retake",
      "type": "string"
    },
    "clearLabel": {
      "default": "Clear",
      "type": "string"
    },
    "errorMessage": {
      "default": "Could not access camera.",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A camera input that captures a photo as a data URL string and can optionally sync with canvas parameters or a form.\n\n## Example\n\n```json\n{\n  \"type\": \"camera-input\",\n  \"props\": {\n    \"label\": \"Photo\",\n    \"param\": \"photo_data_url\",\n    \"facingMode\": \"environment\"\n  }\n}\n```"
}
~~~

## code-editor

Code editor with syntax highlighting.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label displayed above the editor",
      "type": "string"
    },
    "param": {
      "description": "Canvas parameter name to sync the editor content with",
      "type": "string"
    },
    "defaultValue": {
      "default": "",
      "description": "Initial content",
      "type": "string"
    },
    "language": {
      "default": "sql",
      "description": "Syntax highlighting language.",
      "type": "string",
      "enum": [
        "sql",
        "python",
        "javascript",
        "json",
        "markdown"
      ]
    },
    "placeholderText": {
      "default": "Enter code...",
      "type": "string"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "debounceMs": {
      "default": 0,
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles (e.g. \"padding: 8px\")",
      "type": "string"
    }
  },
  "description": "Code editor with multi-language syntax highlighting. Syncs content with a canvas parameter.\n\n## Example \u2014 SQL\n\n```json\n{\n  \"type\": \"code-editor\",\n  \"props\": {\n    \"param\": \"my_query\",\n    \"language\": \"sql\",\n    \"defaultValue\": \"SELECT * FROM {{my_udf}} LIMIT 10\"\n  }\n}\n```\n\n## Example \u2014 Python\n\n```json\n{\n  \"type\": \"code-editor\",\n  \"props\": {\n    \"param\": \"code\",\n    \"language\": \"python\",\n    \"defaultValue\": \"import pandas as pd\"\n  }\n}\n```"
}
~~~

## color-input

Color input with optional param sync.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the color input",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular color input.",
      "type": "string"
    },
    "defaultValue": {
      "default": "#000000",
      "type": "string"
    },
    "format": {
      "default": "hex",
      "description": "Output color format stored in the synced value.",
      "type": "string",
      "enum": [
        "hex",
        "rgb",
        "hsl",
        "hsb"
      ]
    },
    "showAlpha": {
      "default": false,
      "type": "boolean"
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A color input that can optionally sync string color values with canvas parameters. Hex strings are recommended for chart and CSS interoperability.\n\n## Example\n\n```json\n{\n  \"type\": \"color-input\",\n  \"props\": {\n    \"label\": \"Highlight color\",\n    \"param\": \"highlight_color\",\n    \"defaultValue\": \"#2563eb\"\n  }\n}\n```"
}
~~~

## data-catalog

Browse fused.catalog collections, preview one on a map over time and copy the code that reads it

~~~json
{
  "type": "object",
  "properties": {
    "catalog": {
      "description": "The fused.catalog reader whose collections show first: \"imagery\". Defaults to \"imagery\".",
      "type": "string",
      "enum": [
        "imagery"
      ]
    },
    "collection": {
      "description": "The open collection, by id (e.g. \"hls2-s30\"). Accepts a $param reference, which the widget never overwrites. Omit it to start on the list of collections.",
      "type": "string"
    },
    "settingsFor": {
      "description": "The collection the saved settings belong to. The widget writes it with the settings when collection is a $param or {{udf}} reference. While it names a collection other than the open one (the reference now gives another value, or a collection id was typed over the reference), the saved settings are ignored, the open collection shows its defaults, and its first change replaces them.",
      "type": "string"
    },
    "visualize": {
      "description": "What the open collection draws: one of its visuals by name (e.g. \"True colour\") or one of its bands by name. Defaults to its first visual.",
      "type": "string"
    },
    "rgbBands": {
      "description": "For a visual whose bands can be chosen (the AlphaEarth embeddings), the bands drawn as red, green and blue, by name. Defaults to the visual's own.",
      "minItems": 3,
      "maxItems": 3,
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "time": {
      "description": "Dates the open collection reads, \"YYYY-MM-DD/YYYY-MM-DD\". Defaults to its example range. A date that is not a real day, a start after the end, or dates wholly outside what the collection covers show a message under the dates (the last one names the dates it has) and nothing loads until they are fixed.",
      "type": "string"
    },
    "composite": {
      "description": "Period the reader reduces scenes to, or \"none\" for every scene. Defaults to \"weekly\" for daily and weekly collections and \"none\" for the rest; yearly collections take \"none\" or \"all\".",
      "type": "string",
      "enum": [
        "none",
        "day",
        "weekly",
        "biweekly",
        "month",
        "year",
        "all"
      ]
    },
    "reducer": {
      "description": "How a composite period combines its scenes. Defaults to \"first\" for class bands and \"median\" for the rest; class bands take \"first\", \"last\", \"min\" or \"max\", since a median or mean can average two codes into one the data does not have.",
      "type": "string",
      "enum": [
        "median",
        "mean",
        "min",
        "max",
        "first",
        "last"
      ]
    },
    "maskClouds": {
      "description": "Mask the pixels the collection's cloud mask band marks. Only for collections with one. Defaults to false.",
      "type": "boolean"
    },
    "maxCloudPct": {
      "description": "With maskClouds, skip scenes cloudier than this percentage. Defaults to 100.",
      "type": "number",
      "minimum": 0,
      "maximum": 100
    },
    "output": {
      "description": "\"pixels\" draws the image, \"h3\" the H3 cells. Defaults to \"pixels\".",
      "type": "string",
      "enum": [
        "pixels",
        "h3"
      ]
    },
    "h3Res": {
      "description": "H3 resolution for the h3 output: from two levels finer than the data's own (each cell takes the pixel under its centre) to three coarser. Omit it for the data's own resolution.",
      "type": "integer",
      "minimum": 0,
      "maximum": 15
    },
    "basemap": {
      "description": "Basemap under the imagery. Defaults to \"map\".",
      "type": "string",
      "enum": [
        "map",
        "satellite"
      ]
    },
    "centerLng": {
      "description": "Map centre longitude. With centerLat set, the map opens at centerLng, centerLat and zoom; without them it opens on the drawn area or the collection's example area.",
      "type": "number"
    },
    "centerLat": {
      "description": "Map centre latitude. With centerLng set, the map opens at centerLng, centerLat and zoom; without them it opens on the drawn area or the collection's example area.",
      "type": "number"
    },
    "zoom": {
      "description": "Map zoom with centerLng and centerLat. Defaults to 2.",
      "type": "number"
    },
    "area": {
      "description": "The drawn polygon the reader reads inside, as a closed ring of [lng, lat] points. Omit it to read the map view.",
      "type": "array",
      "items": {
        "type": "array",
        "items": [
          {
            "type": "number"
          },
          {
            "type": "number"
          }
        ],
        "minItems": 2,
        "maxItems": 2
      }
    },
    "autoRun": {
      "description": "Load every pan, zoom or setting change straight away instead of on Run. Defaults to false.",
      "type": "boolean"
    },
    "param": {
      "description": "Canvas parameter the widget writes with what the open collection shows: { collection, bounds: [west, south, east, north] or the drawn GeoJSON polygon, time: \"start/end\" or null, bands: [...], mask_clouds, max_cloud_pct when below 100, and composite and reducer when one is picked }. A UDF downstream can pass it to fused.catalog.imagery.",
      "type": "string"
    },
    "style": {
      "description": "CSS string for the outer element.",
      "type": "string"
    }
  },
  "description": "Browses the datasets fused.catalog serves and previews one. The list opens on Featured, a short set of the most used collections, and shows every collection the reader can read by category, as a list or a grid, with a thumbnail, its resolution, time range and bands; a search from Featured looks through every collection, and from a category through that category. Once the catalog index has coverage, a third layout, Map, lists the datasets with data in the map view, each with its thumbnail, ranked by one over the square root of its resolution in metres, times one plus the log of its days with data, times one plus the log of its years with data, times its share of the view up to 20% (a dataset covering 20% of the view or more counts in full, and one covering less slides down as its share shrinks), times a local boost for a dataset with data on less than 2 million km\u00b2, of 2 million km\u00b2 over that area, so zoomed in near it a local dataset leads and slides down as the view grows. A header counts the datasets in the view or at the picked spot; while the list updates its rows stay put, and when the ranking changes they slide to their new places. The picked one opens in place with its description and Open button; a dataset waits behind a Show more line until it covers 0.5% of the view, times its local boost. Type, time (time series, yearly or single date) and resolution filters and the search narrow the list. It draws where the picked one has data as see-through H3 cells sized to the zoom (about 13 to 55 px across, down to res 5 cells of about 16 km, which grow from zoom 7.4 on), with its dates or years on a three-step scale and the cell size under the Legend button (closed until clicked), steps through its years on a time bar under the map (All years draws every year again), and opens it in the explorer at the same place, dates and basemap (Open here; Back returns to the map; a dataset with several scenes a day opens on its last day). A dataset with no data in the view, or at the picked spot, says so and opens with its defaults (Open). The info button only shows what the dataset is. Hovering the map outlines the cell under the pointer and shows how many of the datasets the filters and search allow have data there (and the picked one's dates or years in it); a click lists only the datasets at that spot, with their dates there, and outlines it on the map; the list stays on that spot while the map pans and zooms, until Clear spot or another click. The spot stays the cell that was clicked at every zoom; zoomed out past it, a ring marks where it is. The Map layout opens on the Satellite basemap, and shows a globe when zoomed out. The time bar and cells keep showing the picked one's dates in the view, and Open here opens it at that spot with its dates there, only when it has data there; a click before the answer for the current view or spot is in opens it once it is. A double-click on the map zooms without picking a spot. The map works across the date line; there the explorer asks to move off it before it loads. Opening a collection, at its example area or the Map's place, zooms in until the view is small enough to load, then draws its pixels over the map view straight from the reader (no UDF runs), steps through the scenes of a date range (the last 6 months of a time series by default) on a time bar with the band's mean over time, and gives the UDF code that reads the same area, dates and bands, ready to copy. The Output toggle (Pixels / H3) switches both the map and the code: H3 draws the reader's H3 cells at the data's resolution (the coarsest whose cells are no larger than a pixel: 12 for 30 m, 13 for 10 m), and the code passes that h3_res. Composite (a weekly median by default for daily and weekly collections such as HLS, Landsat, Sentinel-1, MODIS, VIIRS, gridMET and daily sea surface temperature, None for the rest; Daily, Weekly, Biweekly, Monthly, Yearly or Full range, None or Full range for yearly products, by Median, Mean, Min, Max, First or Last, and class bands only by Min, Max, First or Last, First by default) has the reader reduce the scenes to one image per period, and the code passes that composite and reducer. A collection with a cloud mask band (mask_band in the list) has Mask clouds: the reader masks the pixels that band marks and Max cloud skips scenes cloudier than it, and the code passes mask_clouds and max_cloud_pct. The pencil above the zoom buttons draws a polygon (click its points, then double-click or click the first point; Esc cancels): the reader reads only inside it instead of the map view, and the code passes that geometry; the bin clears it and goes back to the view. The download button below them saves each loaded image, styled as on the map, as a PNG in one zip, or with H3 the Parquet the reader returned, named by collection, output and dates. The code always reads what Run loads. The basemap is Map or Satellite. The map has a place search, and Fit to area under the zoom buttons. On the viewer's own canvas, opening a collection writes it and all its settings into these props, every change to the settings, the basemap, the drawn area and the map camera (once a pan, zoom or search settles; Fit to area removes it) is written too, and Back removes them; a value typed into these props wins over a change not yet written, so the widget opens the same way after a reload. When a $param or {{udf}} sets the collection, a new value of it opens that collection, and the settings are saved with settingsFor naming the collection they belong to, so another collection opens with its own defaults. A collection opened from the list while the collection is such a reference lasts for the session only: its changes and Back write nothing. Elsewhere (a shared view, someone else's canvas) changes last for the session only. Auto-run is off by default: the opening view loads, then Run loads the current view (a zoomed-in part of the loaded area too), or every pan, zoom or setting change loads straight away once Auto-run is on; the dotted outline marks the loaded area.\n\n## Example\n\n```json\n{ \"type\": \"data-catalog\", \"props\": { \"style\": \"height: 720px\" } }\n```\n\nOpen one collection and share what it shows:\n\n```json\n{ \"type\": \"data-catalog\", \"props\": { \"collection\": \"hls2-s30\", \"param\": \"imagery\" } }\n```"
}
~~~

## datetime-input

Date, time, or datetime input with optional param sync.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the datetime input",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular datetime input.",
      "type": "string"
    },
    "mode": {
      "default": "date",
      "description": "Input mode. Use date for YYYY-MM-DD, time for HH:mm, or datetime for YYYY-MM-DDTHH:mm.",
      "type": "string",
      "enum": [
        "date",
        "time",
        "datetime"
      ]
    },
    "defaultValue": {
      "default": "",
      "type": "string"
    },
    "min": {
      "type": "string"
    },
    "max": {
      "type": "string"
    },
    "step": {
      "type": "number",
      "exclusiveMinimum": 0
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A date, time, or local datetime input that can optionally sync string values with canvas parameters. Values are stored without timezone conversion.\n\n## Example\n\n```json\n{\n  \"type\": \"datetime-input\",\n  \"props\": {\n    \"label\": \"Start date\",\n    \"param\": \"start_date\",\n    \"mode\": \"date\",\n    \"defaultValue\": \"2026-01-01\"\n  }\n}\n```"
}
~~~

## div

Container for grouping child elements.

~~~json
{
  "type": "object",
  "properties": {
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"display: flex; gap: 8px; padding: 16px\")",
      "type": "string"
    }
  },
  "description": "A generic container for grouping elements. Can contain any child components. Defaults to a flex column.\n\n## Example\n\n```json\n{\n  \"type\": \"div\",\n  \"props\": { \"style\": \"display: flex; gap: 8px; padding: 16px\" },\n  \"children\": [\n    { \"type\": \"text-input\", \"props\": { \"label\": \"Name\", \"param\": \"name\" } },\n    { \"type\": \"button\", \"props\": { \"label\": \"Submit\", \"param\": \"submit\" } }\n  ]\n}\n```"
}
~~~

## donut-chart

Donut chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'label' and 'value' columns."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "innerRadius": {
      "default": 56,
      "description": "Inner radius in pixels (donut hole size).",
      "type": "number"
    },
    "outerRadius": {
      "default": 88,
      "description": "Outer radius in pixels.",
      "type": "number"
    },
    "showLegend": {
      "default": true,
      "description": "Show category legend.",
      "type": "boolean"
    },
    "showLabels": {
      "default": false,
      "description": "Show percentage labels on slices.",
      "type": "boolean"
    },
    "showCenterTotal": {
      "default": true,
      "description": "Show total value text in donut center.",
      "type": "boolean"
    },
    "animationMs": {
      "default": 300,
      "description": "Animation duration in milliseconds. 0 disables animation. Animation only plays on data changes, not on zoom/resize.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string.",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A donut chart powered by DuckDB SQL. Query must return label and value columns.\n\n## Example\n\n```json\n{\n  \"type\": \"donut-chart\",\n  \"props\": {\n    \"sql\": \"SELECT room_type AS label, COUNT(*) AS value FROM {{listings}} GROUP BY 1\",\n    \"title\": \"Listings by Room Type\"\n  }\n}\n```"
}
~~~

## dropdown

Select dropdown with SQL or static options.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the dropdown",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular dropdown.",
      "type": "string"
    },
    "sql": {
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'value' and 'label' columns. Takes precedence over options. Requires at least one {{udf_name}} placeholder.",
      "type": "string"
    },
    "options": {
      "description": "Static array of options. Used when sql is not provided or when sql fails. Each option must have non-empty value and label.",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "value": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "object",
                "propertyNames": {
                  "type": "string"
                },
                "additionalProperties": {}
              }
            ]
          },
          "label": {
            "type": "string"
          }
        },
        "required": [
          "value"
        ],
        "description": "A single dropdown option with value (string or object) and label (displayed). String options with empty value are filtered out."
      }
    },
    "placeholder": {
      "default": "Select an option...",
      "description": "Placeholder text shown when nothing is selected",
      "type": "string"
    },
    "defaultValue": {
      "default": "",
      "description": "Initial value when no canvas/form value exists. Can be a constant string, UDF query (e.g., {{my_udf.default_city[0]}}), or a JSON object matching an option value.",
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        }
      ]
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    },
    "centered": {
      "default": false,
      "description": "If true, centers the dropdown within the node.",
      "type": "boolean"
    },
    "nullable": {
      "default": false,
      "description": "If true, the dropdown does not auto-select the first option when no defaultValue is provided. The param starts cleared/null.",
      "type": "boolean"
    },
    "allowInvalidValue": {
      "default": false,
      "description": "If true, preserves param values that are not present in the current options. If false, clears invalid param values.",
      "type": "boolean"
    },
    "searchable": {
      "default": false,
      "description": "If true, shows a search input inside the dropdown panel.",
      "type": "boolean"
    }
  },
  "description": "A dropdown that syncs with canvas parameters. Prefer `sql` (a DuckDB query with `{{udf_name}}` placeholders returning `value` and `label` columns) for dynamic options from UDF DataFrames. Fall back to the `options` array for static choices.\n\n## Example \u2014 SQL (dynamic)\n\n```json\n{\n  \"type\": \"dropdown\",\n  \"props\": {\n    \"label\": \"Select City\",\n    \"param\": \"city\",\n    \"sql\": \"SELECT DISTINCT city AS value, city AS label FROM {{my_udf}} ORDER BY city\"\n  }\n}\n```\n\n## Example \u2014 static options\n\n```json\n{\n  \"type\": \"dropdown\",\n  \"props\": {\n    \"label\": \"Select Country\",\n    \"param\": \"country\",\n    \"options\": [\n      { \"value\": \"us\", \"label\": \"United States\" },\n      { \"value\": \"uk\", \"label\": \"United Kingdom\" }\n    ]\n  }\n}\n```"
}
~~~

## file-upload

Upload files to S3/fd/gs from a browser picker or param content.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the file upload widget",
      "type": "string"
    },
    "destinationPath": {
      "type": "string",
      "description": "Destination storage path (s3://, fd://, or gs://). Supports $param substitution."
    },
    "sourceMode": {
      "default": "picker",
      "description": "Source for files: picker (browser file picker) or content (param with base64 JSON).",
      "type": "string",
      "enum": [
        "picker",
        "content"
      ]
    },
    "contentParam": {
      "description": "Canvas parameter containing file content as JSON: [{ name, content (base64), contentType? }] or a single object.",
      "type": "string"
    },
    "param": {
      "description": "Optional output parameter. On success, broadcasts a JSON array of { path, fileName } objects.",
      "type": "string"
    },
    "autoUpload": {
      "description": "When true, uploads automatically once the source is ready. Defaults to false for picker and true for content mode.",
      "type": "boolean"
    },
    "uploadLabel": {
      "default": "Upload",
      "type": "string"
    },
    "accept": {
      "description": "Optional accept attribute for the browser file picker.",
      "type": "string"
    },
    "multiple": {
      "default": true,
      "description": "Allow selecting multiple files in picker mode.",
      "type": "boolean"
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "description": "If true, blocks local interactions.",
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "required": [
    "destinationPath"
  ],
  "description": "Uploads files to a configured storage destination after validating write access for the current user token."
}
~~~

## form

Form container that submits child values together.

~~~json
{
  "type": "object",
  "properties": {
    "param": {
      "description": "Optional canvas parameter name to broadcast consolidated form data to. If omitted, each child field is broadcast individually on submit.",
      "type": "string"
    },
    "submitLabel": {
      "default": "Submit",
      "type": "string"
    },
    "submitPosition": {
      "default": "bottom",
      "description": "Position of the submit button",
      "type": "string",
      "enum": [
        "bottom",
        "top"
      ]
    },
    "card": {
      "default": true,
      "description": "If true, wraps the form in a card-like container.",
      "type": "boolean"
    },
    "centered": {
      "default": false,
      "description": "If true, centers the form container within the node.",
      "type": "boolean"
    },
    "title": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 16px; background-color: #f0f0f0\")",
      "type": "string"
    }
  },
  "description": "A form container that collects child input values and submits them on button click. If `param` is provided, all child values are broadcast as one JSON object to that parameter. If omitted, each child field is broadcast individually. Children use their own `param` prop to register with the form. Supported child types: text-input, text-area, number-input, datetime-input, camera-input, color-input, dropdown, slider, and text.\n\n## Example\n\n```json\n{\n  \"type\": \"form\",\n  \"props\": {\n    \"param\": \"form_data\",\n    \"submitLabel\": \"Submit\"\n  },\n  \"children\": [\n    { \"type\": \"text-input\", \"props\": { \"label\": \"Name\", \"param\": \"user_name\" } },\n    {\n      \"type\": \"dropdown\",\n      \"props\": {\n        \"label\": \"City\",\n        \"param\": \"city\",\n        \"sql\": \"SELECT DISTINCT city AS value, city AS label FROM {{my_udf}} ORDER BY city\"\n      }\n    }\n  ]\n}\n```"
}
~~~

## fused-map

Interactive map with tile, UDF and SQL layers.

~~~json
{
  "type": "object",
  "properties": {
    "basemap": {
      "description": "The basemap: a Mapbox style URL (e.g. \"mapbox://styles/mapbox/dark-v11\", \"mapbox://styles/mapbox/light-v11\", \"mapbox://styles/mapbox/satellite-streets-v12\", \"mapbox://styles/mapbox/outdoors-v12\"), any MapLibre/Mapbox GL style.json URL (e.g. CARTO \"https://basemaps.cartocdn.com/gl/positron-gl-style/style.json\"), or \"blank\" for a plain background. The Base map tab offers Dark, Light, Satellite and No map; any other style URL still draws as a custom style. More maps (other Mapbox styles, Esri, OpenStreetMap, USGS, NASA GIBS) are layers, not basemaps: a raster layer with their tileUrl (Add layer \u2192 Base map layers); a Mapbox tileUrl carries no token, the map adds its own when it draws. Omit it so the map follows the app light/dark theme; when the viewer picks a basemap in the switcher it is written into this prop, so only set it when a fixed basemap is wanted. basemapGroups apply to any GL style but Mapbox Standard.",
      "type": "string"
    },
    "basemapGroups": {
      "description": "The basemap's own feature groups: \"label\" (place, road and POI names, icons, shields), \"road\", \"border\", \"building\", \"water\", \"land\". Can be set from the Base map tab.",
      "type": "object",
      "properties": {
        "aboveData": {
          "description": "Base map groups drawn above the data layers instead of under them. [\"label\"] keeps names readable over filled polygons, hexagons and rasters. Groups keep the basemap's own order among themselves.",
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "label",
              "road",
              "border",
              "building",
              "water",
              "land"
            ]
          }
        },
        "hidden": {
          "description": "Base map groups not drawn at all, e.g. [\"road\", \"building\"] for a quieter basemap.",
          "type": "array",
          "items": {
            "type": "string",
            "enum": [
              "label",
              "road",
              "border",
              "building",
              "water",
              "land"
            ]
          }
        }
      }
    },
    "layerBlending": {
      "description": "How the data layers blend where they overlap, one setting for every layer (kepler.gl's Layer blending, same values): \"normal\" (the default, plain alpha), \"additive\" (overlaps grow brighter; reads best on a dark basemap) or \"subtractive\" (overlaps grow darker). Layers draw into the basemap, so the blend mixes with its pixels too. The selection outline and failed-tile squares stay normal, and raster layers stay normal under subtractive (their transparent pixels would black out the basemap). Picking it in the sidebar's Layers tab writes it here; normal removes it.",
      "type": "string",
      "enum": [
        "normal",
        "additive",
        "subtractive"
      ]
    },
    "centerLng": {
      "description": "Map centre longitude (defaults to -98). Setting centerLng or centerLat turns auto-fit off unless autoFit is set explicitly, and the map opens at centerLng/centerLat/zoom on every load or refresh instead of the camera the viewer left behind.",
      "type": "number"
    },
    "centerLat": {
      "description": "Map centre latitude (defaults to 39.5). Setting centerLng or centerLat turns auto-fit off unless autoFit is set explicitly, and the map opens at centerLng/centerLat/zoom on every load or refresh instead of the camera the viewer left behind.",
      "type": "number"
    },
    "zoom": {
      "default": 4,
      "description": "Initial zoom level; only used when auto-fit is off.",
      "type": "number"
    },
    "autoFit": {
      "description": "Fly to the loaded data once on first load: inline GeoJSON plus every visible udf / sql row layer. Defaults to true, or false when centerLng/centerLat is set (an explicit camera wins). Later pans, re-runs and basemap switches leave the camera alone, and a camera the viewer left behind wins unless the config sets centerLng/centerLat. The one exception: when a visible udf row layer's new rows come from a different `udf` or `?k=$param` value and their box mostly misses the previous rows' box (less than half of the two boxes overlap: a dropdown picking another region, say), the map flies to them; a value that keeps roughly the same area (a year, a metric) keeps the camera. Params the map writes itself never count: param, clickParam, hoverParam, selectParam, sourceParam, playbackParam, stateParam, and the $params of filters and showTooltip. Tile layers never report bounds. When off the map opens at centerLng/centerLat/zoom.",
      "type": "boolean"
    },
    "minZoom": {
      "description": "Minimum zoom level (0-24)",
      "type": "number"
    },
    "maxZoom": {
      "description": "Maximum zoom level (0-24)",
      "type": "number"
    },
    "layers": {
      "default": [],
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "string",
            "description": "Unique layer identifier"
          },
          "name": {
            "description": "Display name for the layer",
            "type": "string"
          },
          "type": {
            "description": "Layer type. Omit it to detect from the data: an image \u2192 raster (tiles from a tile UDF, else one image placed at the bounds the run returned or was sent), an H3 cell column \u2192 h3, start/end lat-lng pairs \u2192 arc, one lat-lng pair \u2192 scatterplot, a geometry column \u2192 geojson. The detected type and columns are written into this config once known. geojson: polygons/lines/points from inline data, sql or udf rows (deck-geojson is an alias of geojson; prefer geojson). h3: hexagons from h3Column. scatterplot: point circles. heatmap: point density. arc: source\u2192target arcs. raster: tiles from tileUrl or a udf with tile: true, else a single image from a udf. mvt: tiles from tileUrl, or from udf with tile: true. fused-hex: H3 tiles queried from a Fused server's catalog hex datasets or /h3/query (see source); it is never detected, so set it explicitly. For a shared catalog dataset (fused.catalog.hex.list()) set source {dataset: name, overview: {}} and h3Column (the dataset's hex column). For your own data: partition it with fused.h3.partition, register it with fused.h3.index, then set source {path, overview: {}} and h3Column. Row tiles load from the layer's zoom floor (default zoom 7) and a zoomed-out overview of the whole dataset draws below it. fused-bbox: features of a dataset indexed by bounding box (fused.bbox.index, for tables written by fused.ingest or GeoParquet with a bbox covering), queried per tile from /bbox/query; never detected either. Set source {path, overview: {}}; its rows draw as geojson from the zoom floor (minZoom, default 8) and the boxes of its chunks draw below it. composite: one layer made of several layers (`levels`, each any other layer type), each bound to a map zoom range, for level of detail (coarse aggregates zoomed out, fine cells or shapes zoomed in); it hands over between levels without the map flashing empty. Set levels (and h3Column for fused-hex levels); never detected. imagery: a data catalog imagery collection read for the map view (see the imagery key: collection, visualize, time, ...); never detected, and not a composite level.",
            "type": "string",
            "enum": [
              "mvt",
              "raster",
              "geojson",
              "h3",
              "heatmap",
              "arc",
              "scatterplot",
              "deck-geojson",
              "fused-hex",
              "fused-bbox",
              "imagery",
              "composite"
            ]
          },
          "visible": {
            "default": true,
            "type": "boolean"
          },
          "tileUrl": {
            "description": "Tile URL template with {x}/{y}/{z} placeholders (mvt, raster, tiled h3)",
            "type": "string"
          },
          "minZoom": {
            "description": "Tiled layers only (tileUrl, a udf with tile: true, fused-hex, fused-bbox): the lowest zoom of the layer's data. While the tile zoom is below it no tiles are requested or drawn, so a wide view does not fire thousands of requests. Ignored by non-tiled layers. To hide a layer by zoom without changing what it loads, use visibleMinZoom.",
            "type": "number"
          },
          "maxZoom": {
            "description": "Tiled layers only: the highest zoom of the layer's data. Zoomed in past it, no deeper tiles are requested and the maxZoom tiles keep drawing, enlarged (over-zoomed); the layer does not disappear. Set it to the deepest zoom your tiles differ at to save requests. To hide a layer past a zoom, use visibleMaxZoom. On a composite: the deepest tile zoom of every tiled level (each level's tiles also stop at its own maxZoom, which ends its band); a layer turned into a composite keeps its maxZoom there.",
            "type": "number"
          },
          "visibleMinZoom": {
            "description": "Hides the layer while the map zoom is below this; it shows at exactly this zoom and above. Any layer type. Only the drawing stops: the layer's data, loaded tiles and runs are kept, so it reappears without a refetch. Not the same as minZoom, which is the lowest zoom a tiled layer's data exists at. Omit for no lower limit. Example: 10 shows a detailed layer only once the viewer zooms in to 10.",
            "type": "number",
            "minimum": 0,
            "maximum": 24
          },
          "visibleMaxZoom": {
            "description": "Hides the layer while the map zoom is above this; it shows at exactly this zoom and below. Any layer type. Only the drawing stops: the layer's data, loaded tiles and runs are kept, so it reappears without a refetch. Not the same as maxZoom, past which a tiled layer keeps drawing its maxZoom tiles enlarged. Omit for no upper limit. Example: 12 hides a zoomed-out summary layer once the viewer zooms past 12.",
            "type": "number",
            "minimum": 0,
            "maximum": 24
          },
          "zoomOffset": {
            "description": "Tiled layers only: an integer added to the zoom tiles are requested at. 1 requests tiles one level finer than the map zoom (four times as many, more detail); -1 one level coarser (a quarter as many, useful to generalize H3 tiles). minZoom and maxZoom bound the offset zoom.",
            "type": "number"
          },
          "maxRequests": {
            "description": "Maximum parallel tile requests for tiled layers. 0 means no limit.",
            "type": "number"
          },
          "autoRetry": {
            "description": "Retry failed tiles automatically: a few fetch attempts on transient errors, and a refetch when a failed tile scrolls back into view. Default true. Set false to make a tile fail after one attempt and stay failed until Retry.",
            "type": "boolean"
          },
          "bounds": {
            "description": "Lock a udf tile layer (tile: true) drawn as geojson or deck-geojson to these bounds [minLng, minLat, maxLng, maxLat]: the UDF runs once with bounds passed as a parameter (a JSON string \"[w, s, e, n]\", like the legacy single-viewport run) and the result renders as one static layer, with no per-tile runs and no refetch on pan or zoom. A sql on the layer runs on that one result while locked, and over the tiles in view otherwise. Ignored by other layers: other types (h3, scatterplot, arc, heatmap, raster, mvt) keep their tiles.",
            "minItems": 4,
            "maxItems": 4,
            "type": "array",
            "items": {
              "type": "number"
            }
          },
          "sourceLayer": {
            "description": "Source layer name for MVT tiles (defaults to 'default')",
            "type": "string"
          },
          "data": {
            "description": "Inline GeoJSON FeatureCollection, or one {{name}} placeholder naming a canvas SQL source: an h3-query or sql-runner widget's name (offered by Add layer and wired by an edge automatically), or another map's layer id (draw the edge from that map yourself). The source's rows are read from DuckDB as they are (no UDF runs; its loading and errors show on the layer; it re-queries when the widget fetches again), and the edge from that node to this one grants access, as for a UDF. Add sql to query them ({{source}} or {{name}} reads the rows). Row layers only (geojson, h3, scatterplot, heatmap, arc, or type omitted to detect from the rows): not with tile, udf or tileUrl, nor on raster, mvt or fused-hex. Example: \"{{h3_rows}}\" with h3Column \"hex\"."
          },
          "udf": {
            "description": "UDF placeholder, e.g. {{my_udf}}, {{my_udf?param=value}} or {{my_udf?param=$param_name}}. The UDF is run directly (no share token needed) and re-run when it or a referenced $param_name changes: the whole result as rows for geojson and deck-geojson layers, or per tile when tile is true (a sql then queries the tiles in view). An input in the same widget (slider, number-input, with a defaultValue) can drive it; only the UDF \u2192 widget edge is needed. Combine with sql to query the result (the tiles in view when tile is true). Mutually exclusive with tileUrl.",
            "type": "string"
          },
          "tile": {
            "description": "With udf: run the UDF per XYZ tile (raster \u2192 PNG bitmaps, h3 \u2192 hexagons, geojson \u2192 vector features). Required when type is mvt and the source is a udf. Without it a raster udf layer runs once and draws one image at the bounds the run returned (`image, bounds`) or was sent (the map view at the time of the run, for a UDF with a bounds parameter; moving the map later does not run it again). Tiled layers never auto-fit and ignore the whole-result size limit.",
            "type": "boolean"
          },
          "pixelStride": {
            "description": "Raster udf tile layers only: read every Nth pixel across and down when the tiles in view are read as rows (the layer's sql and its {{layer_id}} SQL source). 1 (the default) reads every pixel; 4 reads one pixel in 16, for queries over wide views. The tiles drawn are unchanged.",
            "type": "integer",
            "minimum": 1,
            "maximum": 9007199254740991
          },
          "sql": {
            "description": "DuckDB SQL query with {{name}} placeholders: a UDF result, or a canvas SQL source (an h3-query or sql-runner widget's name, another map's layer id) read from DuckDB with no UDF run. Rows are converted to GeoJSON for rendering. On a tiled layer (udf with tile: true, or fused-hex) the query runs once over the rows of every tile loaded in the current view, reading them as {{source}}, which takes no ?params (a udf layer may also write its own {{udf_name}}, bare or with exactly its own ?params), and runs again as the view moves (pan, zoom), the query changes or a $param changes; no tile is refetched. WHERE, computed columns, GROUP BY, aggregates, LIMIT, ORDER BY and USING SAMPLE apply to the whole view (before a fused-hex reduce); only a single SELECT (a WITH is fine) over {{source}} runs (no UNION, several statements, other UDFs or joins), and its result must keep the cell column (h3, fused-hex) or the geometry columns (vector layers). A raster udf tile layer's {{source}} is the pixels of the tiles in view, one row per pixel: its bands (one band: value; several: b1, b2, ...; a PNG, JPEG or WebP: r, g, b, a from 0 to 255), lng and lat of the pixel centre, px and py in the tile image, tile_z, tile_x and tile_y. Transparent and nodata pixels are left out; pixelStride thins them. Its result draws instead of the images: as hexagons when it has an H3 cell column (h3Column, or hex, h3, cell_id..., e.g. SELECT h3_latlng_to_cell(lat, lng, 9) AS hex, avg(value) AS value FROM {{source}} GROUP BY 1), else as GeoJSON from a geometry column (e.g. ST_MakeEnvelope) or lat and lng (points); style it with style.fillColor. mvt and tileUrl layers take no sql.",
            "type": "string"
          },
          "filters": {
            "description": "Feature filters applied on the client: range filters on numeric properties, category filters on any property.",
            "type": "array",
            "items": {
              "anyOf": [
                {
                  "type": "object",
                  "properties": {
                    "attr": {
                      "type": "string",
                      "description": "Feature property to filter on"
                    },
                    "type": {
                      "type": "string",
                      "const": "range"
                    },
                    "min": {
                      "description": "Inclusive lower bound, or a `$param` holding one",
                      "anyOf": [
                        {
                          "type": "number"
                        },
                        {
                          "type": "string",
                          "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                          "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                        }
                      ]
                    },
                    "max": {
                      "description": "Inclusive upper bound, or a `$param` holding one",
                      "anyOf": [
                        {
                          "type": "number"
                        },
                        {
                          "type": "string",
                          "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                          "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                        }
                      ]
                    }
                  },
                  "required": [
                    "attr",
                    "type"
                  ]
                },
                {
                  "type": "object",
                  "properties": {
                    "attr": {
                      "type": "string",
                      "description": "Feature property to filter on"
                    },
                    "type": {
                      "type": "string",
                      "const": "categories"
                    },
                    "values": {
                      "anyOf": [
                        {
                          "type": "array",
                          "items": {
                            "anyOf": [
                              {
                                "type": "string"
                              },
                              {
                                "type": "number"
                              },
                              {
                                "type": "boolean"
                              }
                            ]
                          }
                        },
                        {
                          "type": "string",
                          "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                          "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                        }
                      ],
                      "description": "Values to keep (empty keeps every feature), or a `$param` holding the list"
                    }
                  },
                  "required": [
                    "attr",
                    "type",
                    "values"
                  ]
                },
                {
                  "type": "object",
                  "properties": {
                    "attr": {
                      "type": "string",
                      "description": "Feature property holding each row's time: ISO date or datetime text (no zone reads as UTC), other common date text, or an epoch number in seconds, milliseconds, microseconds or nanoseconds (told apart by size)"
                    },
                    "type": {
                      "type": "string",
                      "const": "time"
                    },
                    "min": {
                      "description": "Inclusive start of the time window: ISO date or datetime, epoch milliseconds, or a `$param` holding either",
                      "anyOf": [
                        {
                          "type": "number"
                        },
                        {
                          "type": "string"
                        }
                      ]
                    },
                    "max": {
                      "description": "Inclusive end of the time window: ISO date or datetime, epoch milliseconds, or a `$param` holding either",
                      "anyOf": [
                        {
                          "type": "number"
                        },
                        {
                          "type": "string"
                        }
                      ]
                    },
                    "playback": {
                      "description": "Open the map's time playback bar on this filter when the map loads. The bar plays one filter at a time; its clock button sets and clears this",
                      "type": "boolean"
                    },
                    "playbackOptions": {
                      "description": "The playback bar's settings for this filter, kept while the bar is closed. Every key is optional; one at its default is left out",
                      "type": "object",
                      "properties": {
                        "mode": {
                          "description": "How the playback bar plays: auto (default: a click on the chart shows one bar, a drag a window), window (a window of fixed width moves), point (one histogram bar at a time), cumulative (the start pinned on the first time, the end grows)",
                          "type": "string",
                          "enum": [
                            "auto",
                            "window",
                            "point",
                            "cumulative"
                          ]
                        },
                        "skipEmpty": {
                          "description": "Play jumps over stretches with no rows instead of crossing them at one pace (default false). Point mode always skips",
                          "type": "boolean"
                        },
                        "interval": {
                          "description": "One histogram bar's length as `<step>-<unit>`, unit one of millisecond, second, minute, hour, day, week, month, year (`1-day`, `15-minute`), aligned on the calendar of `timezone`; also what one point plays. Absent: 100 equal bars over the data's time range",
                          "type": "string"
                        },
                        "timezone": {
                          "description": "IANA time zone the bar prints times and aligns intervals in (`Europe/Paris`); default UTC",
                          "type": "string"
                        },
                        "timeFormat": {
                          "description": "Clock the bar prints times with; default 24-hour",
                          "type": "string",
                          "enum": [
                            "12-hour",
                            "24-hour"
                          ]
                        },
                        "yAxis": {
                          "description": "The playback chart's y axis; absent, it counts rows",
                          "type": "object",
                          "properties": {
                            "field": {
                              "description": "Numeric property the chart plots per bar instead of the row count",
                              "type": "string"
                            },
                            "aggregation": {
                              "description": "How the field's values in one bar combine; default average",
                              "type": "string",
                              "enum": [
                                "average",
                                "sum",
                                "maximum",
                                "minimum",
                                "median",
                                "stdev"
                              ]
                            },
                            "fit": {
                              "description": "Fit the y range to the values instead of starting at 0 (default false)",
                              "type": "boolean"
                            }
                          }
                        },
                        "collapsed": {
                          "description": "The playback bar shows as one slim row, without its chart (default false); the chevron on the bar sets and clears this",
                          "type": "boolean"
                        },
                        "speed": {
                          "description": "Speed multiplier play runs at, any number above 0 (default 1)",
                          "type": "number"
                        }
                      }
                    }
                  },
                  "required": [
                    "attr",
                    "type"
                  ]
                }
              ]
            }
          },
          "geometryColumn": {
            "description": "Column containing the geometry: GeoJSON strings (use ST_AsGeoJSON in SQL), GeoJSON objects, or WKB blobs as stored by GeoDataFrame outputs. Defaults to 'geometry'.",
            "type": "string"
          },
          "h3Column": {
            "description": "Column containing H3 hex indexes (h3 layer type). Auto-detected from common names (hex, h3, ...) when omitted.",
            "type": "string"
          },
          "latColumn": {
            "description": "Column for latitude (point data). Defaults to 'lat'.",
            "type": "string"
          },
          "lngColumn": {
            "description": "Column for longitude (point data). Defaults to 'lng'.",
            "type": "string"
          },
          "startLatColumn": {
            "description": "Column for the arc start latitude (arc layer type).",
            "type": "string"
          },
          "startLngColumn": {
            "description": "Column for the arc start longitude (arc layer type).",
            "type": "string"
          },
          "endLatColumn": {
            "description": "Column for the arc end latitude (arc layer type).",
            "type": "string"
          },
          "endLngColumn": {
            "description": "Column for the arc end longitude (arc layer type).",
            "type": "string"
          },
          "tooltip": {
            "description": "Show tooltip on hover. true = all properties, string[] = specific properties. Off for data rows when unset. A fused-hex overview cell always shows its hover (cell, rows, rows in window) unless this is false.",
            "anyOf": [
              {
                "type": "boolean"
              },
              {
                "type": "array",
                "items": {
                  "type": "string"
                }
              }
            ]
          },
          "legend": {
            "description": "Show color legend for this layer. true = auto title (the layer's name), {title} = custom title; unset or false: none. It shows fillColor's scale when fillColor is data-driven, else lineColor's when fillColor is unset and lineColor is data-driven; a single-colour fillColor shows none.",
            "anyOf": [
              {
                "type": "boolean"
              },
              {
                "type": "object",
                "properties": {
                  "title": {
                    "type": "string"
                  }
                }
              }
            ]
          },
          "source": {
            "description": "fused-hex and fused-bbox. fused-bbox reads only path, overview {minZoom, extent}, variables (columns to fetch; all when unset) and maxRowGroups, e.g. {path: 's3://bucket/table/', overview: {}}. fused-hex: the server endpoint and query each XYZ tile's bbox is sent to. For your own data, set path to an indexed folder and overview to {}; the layer then also needs h3Column. Example: {path: 's3://bucket/indexed/', overview: {}} with h3Column 'hex' and style.fillColor {type: 'continuous', attr: 'temp'}. composite: optional source options shared by every level that reads a source (variables, loader, timeColumn, reduce, limit, ...), merged under each level's own source; path and endpoint here are never inherited (always the level's own), though they make a level without a type a fused-hex level. overview is not drawn by a composite (a layer turned into one keeps it here, so turning it back restores it).",
            "type": "object",
            "properties": {
              "endpoint": {
                "description": "Bbox query endpoint on a Fused server: a full URL or a path relative to the current server root. Supported: /h3/query and /catalog/hex/{name}/query. Defaults to the catalog query of `dataset` when it is set, else /h3/query when path is set.",
                "type": "string"
              },
              "dataset": {
                "description": "Name of a shared catalog hex dataset (the names fused.catalog.hex.list() returns, e.g. era5_daily). Sets the endpoint to /catalog/hex/{name}/query when none is given. Needs the layer's h3Column (the dataset's indexed space column). Use either dataset or path.",
                "type": "string"
              },
              "path": {
                "description": "Indexed dataset location, e.g. s3://bucket/indexed/data/. Sets the endpoint to /h3/query when none is given. Needs the layer's h3Column (the location's indexed space column, 'hex' for what fused.h3.partition writes). The folder must be hex-sorted H3 parquet that fused.h3.partition wrote and fused.h3.index registered for your team (run partition, then index; pass chunk_res_offset to partition for the chunk-level overview). Use either path or dataset.",
                "type": "string"
              },
              "dateMin": {
                "description": "Inclusive start of the time window (ISO date or datetime).",
                "type": "string"
              },
              "dateMax": {
                "description": "Inclusive end of the time window (ISO date or datetime).",
                "type": "string"
              },
              "variables": {
                "description": "Measurement columns to fetch. Defaults to the attributes the style, tooltip and filters name, or every column when none do.",
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "reduce": {
                "description": "How each hex's rows across the time window collapse to one value: latest (default) or first keep one time step; mean, min, max and sum aggregate every numeric variable and add count, date_min and date_max. Ignored while the layer's time filter on its time column holds one instant (time playback, experimental): the layer then draws that time step.",
                "type": "string",
                "enum": [
                  "latest",
                  "first",
                  "mean",
                  "min",
                  "max",
                  "sum"
                ]
              },
              "hour": {
                "description": "Datasets with an `hour` column only: keep rows for this hour of the day before reducing.",
                "type": "integer",
                "minimum": 0,
                "maximum": 23
              },
              "timeColumn": {
                "description": "Column holding each row's time, used to order rows for latest/first and, with time playback (experimental), the column a time filter plays the layer's time steps on. Set it for datasets with a time column.",
                "type": "string"
              },
              "limit": {
                "description": "Server row cap per tile request (the endpoint's `limit`)",
                "type": "integer",
                "exclusiveMinimum": 0,
                "maximum": 9007199254740991
              },
              "maxRowGroups": {
                "description": "Server row group cap per tile request (`max_row_groups`)",
                "type": "integer",
                "exclusiveMinimum": 0,
                "maximum": 9007199254740991
              },
              "overview": {
                "type": "object",
                "properties": {
                  "minZoom": {
                    "description": "The overview needs the layer's zoom floor above this (default 3). It draws at every zoom below the floor, where row tiles start.",
                    "type": "integer",
                    "minimum": 0,
                    "maximum": 9007199254740991
                  },
                  "extent": {
                    "description": "[west, south, east, north] the overview looks up files in, with west < east (boxes crossing the antimeridian are not supported). Row tiles are also confined to it: none are requested outside it. Cells are drawn only inside it, in the overview and in rows, by cell centre. Defaults to the whole world.",
                    "type": "array",
                    "items": [
                      {
                        "type": "number"
                      },
                      {
                        "type": "number"
                      },
                      {
                        "type": "number"
                      },
                      {
                        "type": "number"
                      }
                    ]
                  },
                  "chunkMinZoom": {},
                  "mode": {},
                  "statistic": {},
                  "attr": {},
                  "resolution": {}
                },
                "description": "Zoomed-out view below the layer's zoom floor, drawn from one request, so `overview: {}` is all it takes. Each cell is a file's H3 cell (file level) or, when the location was partitioned chunk-aligned (fused.h3.partition with chunk_res_offset) and has at most 100,000 distinct chunk cells, one row-group chunk (chunk level). The server picks the level. Default at both levels: cells fill light by row count with grey outlines, not coloured by the layer's colour. Cells carry only their row counts, never column values, at either level. Hovering a cell shows it, its row count and the rows the current date window reads. Available for a catalog `dataset` and /h3/query. style.overview overrides the colours."
              },
              "loader": {
                "description": "How each tile's row groups are read. auto (the default) reads them in the browser where the viewer can (a signed-in viewer with an execution environment, on the client's own server), and otherwise, or when the browser fails to read a tile before its first page (the plan is refused, the loader cannot start, storage fails; once the browser cannot read at all every tile is), through the regional reader service when the client is configured with one, then the server. A failure after a tile's first page stands as that tile's error. server has the server read them and answer Parquet pages. browser reads the row groups from object storage in the browser, from a plan (format=browser) that the regional reader answers when the client is configured with one, else the server (/h3/query only); it does not fall back to the server on failure, but a viewer without a token or execution environment (so no plan request, e.g. a share link) reads through the server. reader sends the query to the regional reader service (fast path for read-only Parquet pages) when the client is configured with one, and falls back to server when it is not configured or refuses the request. A catalog dataset (source.dataset, or a /catalog/hex/{name}/query endpoint) can be read in the browser only when the client is configured with a regional reader, which plans it; without one, auto and browser both read it through the regional reader, then the server.",
                "type": "string",
                "enum": [
                  "auto",
                  "server",
                  "browser",
                  "reader"
                ]
              },
              "maxChunks": {
                "description": "Browser and auto loaders only: most chunks (storage range requests) the browser may fetch for one tile page. Defaults to 1000. With auto, a tile whose plan is over the limit before its first page is read through the regional reader or the server instead; with browser, it is not loaded and the layer shows a warning naming the value to set here.",
                "type": "integer",
                "exclusiveMinimum": 0,
                "maximum": 9007199254740991
              }
            }
          },
          "style": {
            "type": "object",
            "properties": {
              "fillColor": {
                "description": "Fill color (source colour for arc, weight attr for heatmap): [r,g,b] or [r,g,b,a] array, CSS string, or data-driven {type:\"continuous\", attr, domain?:[min,max], palette?, steps?, reverse?, nullColor?, scaleType?:\"quantize\"|\"quantile\"} | {type:\"categorical\", attr, colors?:{value:\"#hex\"}, palette?, nullColor?} | per-row {type:\"rgb\", attr} (a column holding the colour of each row: [r,g,b(,a)] list, \"#hex\"/\"rgb()\" text or 0xRRGGBB integer) or {type:\"rgb\", r, g, b, a?} (channel columns 0-255; a may be a number). See the component description for palette names.",
                "properties": {
                  "palette": {
                    "$ref": "#/$defs/fusedMapPalette"
                  }
                }
              },
              "lineColor": {
                "description": "Stroke color (target colour for arc): [r,g,b] or [r,g,b,a] array, CSS string, or the same data-driven {type:\"continuous\"|\"categorical\"|\"rgb\", ...} object as fillColor. Shapes, hexagons and points draw no outline by default: setting lineColor or lineWidth turns it on.",
                "properties": {
                  "palette": {
                    "$ref": "#/$defs/fusedMapPalette"
                  }
                }
              },
              "lineWidth": {
                "description": "Stroke width in pixels. Shapes, hexagons and points draw no outline unless lineColor or lineWidth is set; 0 turns a configured outline off. Line features of a geojson layer always draw.",
                "type": "number"
              },
              "opacity": {
                "description": "Layer opacity 0-1",
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "pointRadius": {
                "description": "Circle radius for point features",
                "type": "number"
              },
              "minPixels": {
                "description": "Smallest width on screen, in pixels, of a polygon or an H3 cell. A shape keeps its real geometry until it would draw smaller, then stays this wide about its own centre (and may overlap its neighbours), so it still shows zoomed all the way out, as a stroke and a point do. Defaults to 2; 0 lets shapes shrink with the map. Not applied to extruded shapes.",
                "type": "number",
                "minimum": 0
              },
              "coverage": {
                "description": "H3 hex coverage 0-1 (1 = no gap, 0.8 = small gaps). Defaults to 1 for fused-hex layers, 0.9 for other hex layers.",
                "type": "number",
                "minimum": 0,
                "maximum": 1
              },
              "coverageAttr": {
                "description": "Hex layers (h3, fused-hex): numeric column that sizes each cell. Its value is mapped from coverageDomain onto a size factor in coverageRange, and the cell draws at coverage times that factor, so coverage stays the largest size. A cell with no value draws at the low end. Unset: every cell draws at coverage.",
                "type": "string"
              },
              "coverageDomain": {
                "description": "Values of coverageAttr mapped from, [low, high]: low draws at coverageRange[0], high at coverageRange[1], values between scale linearly and values outside clamp to the nearer end. Defaults to [0, 1], so set it to the column's range (e.g. [0, 500]).",
                "minItems": 2,
                "maxItems": 2,
                "type": "array",
                "items": {
                  "type": "number"
                }
              },
              "coverageRange": {
                "description": "Size factors 0-1 that coverageDomain maps to, [low, high], each times coverage. Defaults to [0, 1]; [0.2, 1] keeps the smallest cells visible.",
                "minItems": 2,
                "maxItems": 2,
                "type": "array",
                "items": {
                  "type": "number",
                  "minimum": 0,
                  "maximum": 1
                }
              },
              "extruded": {
                "description": "Enable 3D extrusion (h3, fused-hex, geojson, deck-geojson, mvt)",
                "type": "boolean"
              },
              "elevationAttr": {
                "description": "Feature property to use for extrusion height",
                "type": "string"
              },
              "elevationScale": {
                "description": "Multiplier for extrusion height values",
                "type": "number"
              },
              "labels": {
                "description": "Text labels drawn next to every point, always shown (not on hover), as kepler.gl's point layer Labels: one entry per label, each showing one column's value, e.g. [{field: \"name\"}, {field: \"score\", position: \"bottom\", size: 14}]. Points only (Point and MultiPoint features of scatterplot, geojson, deck-geojson, mvt and fused-bbox layers; polygons and lines get none). Labels sharing a position stack instead of overlapping. A label hides with its point (filters, time playback, the layer hidden) and follows the layer's opacity. Unset or []: no labels.",
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "field": {
                      "type": "string",
                      "description": "Column whose value each point shows as text. A point with no value (null, empty) shows none; a column the rows lack shows nothing."
                    },
                    "color": {
                      "description": "Text colour: [r,g,b] or [r,g,b,a] array or CSS string. Unset: follows the basemap, white [255,255,255] on a dark one and near-black [20,20,20] on a light one.",
                      "anyOf": [
                        {
                          "minItems": 3,
                          "maxItems": 4,
                          "type": "array",
                          "items": {
                            "type": "number",
                            "minimum": 0,
                            "maximum": 255
                          }
                        },
                        {
                          "type": "string"
                        }
                      ]
                    },
                    "size": {
                      "description": "Font size 1-100 (default 18), drawn at two thirds of it in pixels, as kepler.gl does.",
                      "type": "number",
                      "minimum": 1,
                      "maximum": 100
                    },
                    "weight": {
                      "description": "Font weight 100-900 (default 400).",
                      "type": "number",
                      "minimum": 100,
                      "maximum": 900
                    },
                    "outlineWidth": {
                      "description": "Width of the text's outline, 0-1 (default 0: no outline).",
                      "type": "number",
                      "minimum": 0,
                      "maximum": 1
                    },
                    "outlineColor": {
                      "description": "Outline colour once outlineWidth is above 0. Unset: contrasts with the default text, near-black on a dark basemap and white on a light one.",
                      "anyOf": [
                        {
                          "minItems": 3,
                          "maxItems": 4,
                          "type": "array",
                          "items": {
                            "type": "number",
                            "minimum": 0,
                            "maximum": 255
                          }
                        },
                        {
                          "type": "string"
                        }
                      ]
                    },
                    "background": {
                      "description": "Draw a box behind the text (default false).",
                      "type": "boolean"
                    },
                    "backgroundColor": {
                      "description": "The box's colour when background is on. Unset: contrasts with the default text, near-black on a dark basemap and white on a light one.",
                      "anyOf": [
                        {
                          "minItems": 3,
                          "maxItems": 4,
                          "type": "array",
                          "items": {
                            "type": "number",
                            "minimum": 0,
                            "maximum": 255
                          }
                        },
                        {
                          "type": "string"
                        }
                      ]
                    },
                    "position": {
                      "description": "Where the text sits around its point: \"top-left\", \"top\", \"top-right\", \"left\", \"center\", \"right\" (default), \"bottom-left\", \"bottom\" or \"bottom-right\". Off-centre text keeps clear of the point's radius.",
                      "type": "string",
                      "enum": [
                        "top-left",
                        "top",
                        "top-right",
                        "left",
                        "center",
                        "right",
                        "bottom-left",
                        "bottom",
                        "bottom-right"
                      ]
                    },
                    "rotationField": {
                      "description": "Numeric column holding each label's rotation in degrees, counter-clockwise. Unset: no rotation.",
                      "type": "string"
                    }
                  },
                  "required": [
                    "field"
                  ]
                }
              },
              "hideOverlappingLabels": {
                "description": "With labels: hide a point's labels where they would overlap another point's labels on this layer; a point's labels show or hide together (default false: every label draws).",
                "type": "boolean"
              },
              "overview": {
                "description": "fused-hex only, optional: overrides how the overview cells (source.overview) draw; leave it out for the defaults, which need no setting. Defaults, at both levels: light fill by row count at opacity 0.35, no outline (set lineWidth for #afafaf outlines), not coloured by the layer's colour. Cells carry only row counts (row_count_total, row_count_window), so a colour can only be data-driven by those; hovering a cell shows it and its row counts. Example: {fillColor: [255, 140, 0], opacity: 0.5, lineWidth: 0}. null clears a configured block (a layer switched out of fused-hex).",
                "anyOf": [
                  {
                    "type": "object",
                    "properties": {
                      "fillColor": {
                        "description": "Unset or \"auto\": a light fill by row_count_total at both levels, so the overview does not read as data coloured by a column. A single colour fills the cells; null draws no fill; \"inherit\" takes the layer's fillColor (a single colour is used as is; a data-driven one falls back to the row-count fill, since cells carry no column values); or a data-driven {type:\"continuous\"|\"categorical\", attr, ...} over the only cell properties: row_count_total (rows in the cell's files or chunk) and row_count_window (rows the current date window reads). Any other attr falls back to the row-count fill."
                      },
                      "opacity": {
                        "description": "Opacity 0-1 of the overview cells, fill and outline alike. Defaults to 0.35; with fillColor \"inherit\" of a single colour at the chunk level, the layer's own opacity.",
                        "type": "number",
                        "minimum": 0,
                        "maximum": 1
                      },
                      "lineColor": {
                        "description": "Colour of the outline once lineWidth is set. Unset or \"auto\": #afafaf at both levels. A single colour; \"inherit\" takes the layer's lineColor (a data-driven one falls back to #afafaf); or a data-driven {type:\"continuous\"|\"categorical\", attr, ...} over the same cell properties as fillColor."
                      },
                      "lineWidth": {
                        "description": "Overview cell stroke width in pixels. Defaults to 0 at both levels (no outline): set it to outline the cells.",
                        "type": "number",
                        "minimum": 0
                      },
                      "coverage": {
                        "description": "Overview cell coverage, 0\u20131. Defaults to 1.",
                        "type": "number",
                        "minimum": 0,
                        "maximum": 1
                      },
                      "stat": {
                        "description": "No longer used and ignored: overview cells carry no column statistics. Accepted so saved configs that set it still load.",
                        "type": "string",
                        "enum": [
                          "max",
                          "min"
                        ]
                      }
                    }
                  },
                  {
                    "type": "null"
                  }
                ]
              }
            }
          },
          "imagery": {
            "type": "object",
            "properties": {
              "collection": {
                "type": "string",
                "description": "The catalog collection to read, by name (as the data catalog's Imagery tab lists them, e.g. \"sentinel-2-l2a\")."
              },
              "visualize": {
                "description": "What the layer draws: one of the collection's visuals by name (e.g. \"True colour\") or one of its bands by name. Defaults to its first visual.",
                "type": "string"
              },
              "rgbBands": {
                "description": "For a visual whose bands can be chosen (the AlphaEarth embeddings), the bands drawn as red, green and blue, by name. Defaults to the visual's own.",
                "minItems": 3,
                "maxItems": 3,
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "time": {
                "description": "Dates to read, \"YYYY-MM-DD/YYYY-MM-DD\". Defaults to the collection's example range. Dates that are not real days, a start after the end, or dates wholly outside what the collection covers are an error on the layer and nothing loads until they are fixed. Ignored for collections without dates.",
                "type": "string"
              },
              "composite": {
                "description": "Period the reader reduces scenes to, or \"none\" for every scene. Defaults to \"weekly\" for daily and weekly collections and \"none\" for the rest; yearly collections take \"none\" or \"all\". With several periods in the dates the layer draws the latest one with full coverage.",
                "type": "string",
                "enum": [
                  "none",
                  "day",
                  "weekly",
                  "biweekly",
                  "month",
                  "year",
                  "all"
                ]
              },
              "reducer": {
                "description": "How a composite period combines its scenes. Defaults to \"first\" for class bands and \"median\" for the rest; class bands take \"first\", \"last\", \"min\" or \"max\".",
                "type": "string",
                "enum": [
                  "median",
                  "mean",
                  "min",
                  "max",
                  "first",
                  "last"
                ]
              },
              "maskClouds": {
                "description": "Mask the pixels the collection's cloud mask band marks. Only for collections with one. Defaults to false.",
                "type": "boolean"
              },
              "maxCloudPct": {
                "description": "With maskClouds, skip scenes cloudier than this percentage. Defaults to 100.",
                "type": "number",
                "minimum": 0,
                "maximum": 100
              },
              "output": {
                "description": "\"pixels\" draws the image, \"h3\" the H3 cells. Defaults to \"pixels\".",
                "type": "string",
                "enum": [
                  "pixels",
                  "h3"
                ]
              },
              "h3Res": {
                "description": "H3 resolution for the h3 output: from two levels finer than the data's own to three coarser. Omit it to read at the data's own resolution, or coarser where the view holds more cells than one read takes.",
                "type": "integer",
                "minimum": 0,
                "maximum": 15
              },
              "playback": {
                "description": "Open the map's time playback bar on this layer when the map loads, stepping through its composite periods one at a time (dated collections with a composite other than none or all). The clock button beside its dates sets and clears this",
                "type": "boolean"
              },
              "playbackAt": {
                "description": "The period the playback bar last showed, as its first day (ISO date); written by the bar. While the bar is open the layer draws the period holding it",
                "type": "string"
              },
              "playbackOptions": {
                "description": "The playback bar's settings for this layer, kept while the bar is closed (collapsed, speed). Every key is optional; one at its default is left out",
                "type": "object",
                "properties": {
                  "mode": {
                    "description": "How the playback bar plays: auto (default: a click on the chart shows one bar, a drag a window), window (a window of fixed width moves), point (one histogram bar at a time), cumulative (the start pinned on the first time, the end grows)",
                    "type": "string",
                    "enum": [
                      "auto",
                      "window",
                      "point",
                      "cumulative"
                    ]
                  },
                  "skipEmpty": {
                    "description": "Play jumps over stretches with no rows instead of crossing them at one pace (default false). Point mode always skips",
                    "type": "boolean"
                  },
                  "interval": {
                    "description": "One histogram bar's length as `<step>-<unit>`, unit one of millisecond, second, minute, hour, day, week, month, year (`1-day`, `15-minute`), aligned on the calendar of `timezone`; also what one point plays. Absent: 100 equal bars over the data's time range",
                    "type": "string"
                  },
                  "timezone": {
                    "description": "IANA time zone the bar prints times and aligns intervals in (`Europe/Paris`); default UTC",
                    "type": "string"
                  },
                  "timeFormat": {
                    "description": "Clock the bar prints times with; default 24-hour",
                    "type": "string",
                    "enum": [
                      "12-hour",
                      "24-hour"
                    ]
                  },
                  "yAxis": {
                    "description": "The playback chart's y axis; absent, it counts rows",
                    "type": "object",
                    "properties": {
                      "field": {
                        "description": "Numeric property the chart plots per bar instead of the row count",
                        "type": "string"
                      },
                      "aggregation": {
                        "description": "How the field's values in one bar combine; default average",
                        "type": "string",
                        "enum": [
                          "average",
                          "sum",
                          "maximum",
                          "minimum",
                          "median",
                          "stdev"
                        ]
                      },
                      "fit": {
                        "description": "Fit the y range to the values instead of starting at 0 (default false)",
                        "type": "boolean"
                      }
                    }
                  },
                  "collapsed": {
                    "description": "The playback bar shows as one slim row, without its chart (default false); the chevron on the bar sets and clears this",
                    "type": "boolean"
                  },
                  "speed": {
                    "description": "Speed multiplier play runs at, any number above 0 (default 1)",
                    "type": "number"
                  }
                }
              }
            },
            "required": [
              "collection"
            ],
            "description": "imagery only, required there: the data catalog collection the layer reads and how. The layer reads the map view whenever it settles (a view too large for the collection's resolution shows a message on the layer and loads nothing until zoomed in), and draws one image per scene footprint, or H3 cells with output h3."
          },
          "levels": {
            "description": "composite only, required there: the levels, each an ordinary layer (any type but composite) bound to a map zoom range. Exactly one level draws at a time, the one whose [minZoom, maxZoom) holds the map zoom (where ranges overlap, the one with the highest minZoom; a zoom no level covers draws nothing). A level without a data source yet, or a fused-hex level with a path but no h3Column, draws nothing and is no error while another level draws: the level below it, where their ranges touch, draws over its range. Crossing into another level keeps the previous level drawing until the new level has loaded the view (a tiled level: its tiles in view; a row level: its rows), then they swap in one frame, so the map never flashes empty. A level is read and drawn exactly as a layer of its type: it may set any layer key (type, source, udf, tile, data, sql, tileUrl, sourceLayer, filters, h3Column, latColumn, geometryColumn, tooltip, legend, style, zoomOffset, maxRequests, autoRetry, ...). The composite holds the defaults and a level stores only what differs: objects (style, source, legend) merge key by key over the composite's, a fillColor or lineColor replaces the composite's whole, arrays (tooltip) and plain values (udf, type, ...) replace, null unsets the composite's value at that level. Data: a level takes each of the composite's udf, data and tileUrl it does not set itself (null unsets that one only), except what cannot stand next to its own: a level reading its own source path or endpoint takes none, one with its own {{name}} data takes no udf or tileUrl, one with its own udf or tileUrl takes no data (a level's own udf next to the composite's tileUrl draws the tile URL, as a layer with both does; tileUrl: null there unsets it). sql and filters STACK instead: the composite's query and filters apply at every level, always; a level's own sql runs first and the composite's sql over its result (one query), and a row must pass the level's filters and the composite's (null or unset on a level adds nothing). The composite's `source` holds options shared by every source level (variables, loader, timeColumn, reduce, limit, ...); path and endpoint are always the level's own. A level without a type is fused-hex when it (or the composite) names a source path or endpoint, else detected from its data. visible, visibleMinZoom and visibleMaxZoom are the composite's only (a level's are ignored). A level's `id` is its own key within the composite, not a layer id: give each level an `id` (e.g. \"z4\") so editing the list keeps the right level on screen. Each level keeps its own colour scale. A composite filter on a column a level does not fetch (not in its source.variables, or absent from its rows) is skipped at that level; a level's own filters always apply. Example: [{id: \"z0\", maxZoom: 6, source: {path: \"s3://b/res5/\"}}, {id: \"z6\", minZoom: 6, maxZoom: 10, type: \"scatterplot\", data: \"{{points}}\", sql: \"SELECT * FROM {{points}} WHERE pop > 1000\"}, {id: \"z10\", minZoom: 10, type: \"geojson\", udf: \"{{buildings}}\", tile: true, tooltip: [\"name\"]}].",
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "tileUrl": {
                  "anyOf": [
                    {
                      "description": "Tile URL template with {x}/{y}/{z} placeholders (mvt, raster, tiled h3)",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Tile URL template with {x}/{y}/{z} placeholders (mvt, raster, tiled h3)"
                },
                "zoomOffset": {
                  "anyOf": [
                    {
                      "description": "Tiled layers only: an integer added to the zoom tiles are requested at. 1 requests tiles one level finer than the map zoom (four times as many, more detail); -1 one level coarser (a quarter as many, useful to generalize H3 tiles). minZoom and maxZoom bound the offset zoom.",
                      "type": "number"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Tiled layers only: an integer added to the zoom tiles are requested at. 1 requests tiles one level finer than the map zoom (four times as many, more detail); -1 one level coarser (a quarter as many, useful to generalize H3 tiles). minZoom and maxZoom bound the offset zoom."
                },
                "maxRequests": {
                  "anyOf": [
                    {
                      "description": "Maximum parallel tile requests for tiled layers. 0 means no limit.",
                      "type": "number"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Maximum parallel tile requests for tiled layers. 0 means no limit."
                },
                "autoRetry": {
                  "anyOf": [
                    {
                      "description": "Retry failed tiles automatically: a few fetch attempts on transient errors, and a refetch when a failed tile scrolls back into view. Default true. Set false to make a tile fail after one attempt and stay failed until Retry.",
                      "type": "boolean"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Retry failed tiles automatically: a few fetch attempts on transient errors, and a refetch when a failed tile scrolls back into view. Default true. Set false to make a tile fail after one attempt and stay failed until Retry."
                },
                "bounds": {
                  "anyOf": [
                    {
                      "description": "Lock a udf tile layer (tile: true) drawn as geojson or deck-geojson to these bounds [minLng, minLat, maxLng, maxLat]: the UDF runs once with bounds passed as a parameter (a JSON string \"[w, s, e, n]\", like the legacy single-viewport run) and the result renders as one static layer, with no per-tile runs and no refetch on pan or zoom. A sql on the layer runs on that one result while locked, and over the tiles in view otherwise. Ignored by other layers: other types (h3, scatterplot, arc, heatmap, raster, mvt) keep their tiles.",
                      "minItems": 4,
                      "maxItems": 4,
                      "type": "array",
                      "items": {
                        "type": "number"
                      }
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Lock a udf tile layer (tile: true) drawn as geojson or deck-geojson to these bounds [minLng, minLat, maxLng, maxLat]: the UDF runs once with bounds passed as a parameter (a JSON string \"[w, s, e, n]\", like the legacy single-viewport run) and the result renders as one static layer, with no per-tile runs and no refetch on pan or zoom. A sql on the layer runs on that one result while locked, and over the tiles in view otherwise. Ignored by other layers: other types (h3, scatterplot, arc, heatmap, raster, mvt) keep their tiles."
                },
                "sourceLayer": {
                  "anyOf": [
                    {
                      "description": "Source layer name for MVT tiles (defaults to 'default')",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Source layer name for MVT tiles (defaults to 'default')"
                },
                "data": {
                  "anyOf": [
                    {
                      "description": "Inline GeoJSON FeatureCollection, or one {{name}} placeholder naming a canvas SQL source: an h3-query or sql-runner widget's name (offered by Add layer and wired by an edge automatically), or another map's layer id (draw the edge from that map yourself). The source's rows are read from DuckDB as they are (no UDF runs; its loading and errors show on the layer; it re-queries when the widget fetches again), and the edge from that node to this one grants access, as for a UDF. Add sql to query them ({{source}} or {{name}} reads the rows). Row layers only (geojson, h3, scatterplot, heatmap, arc, or type omitted to detect from the rows): not with tile, udf or tileUrl, nor on raster, mvt or fused-hex. Example: \"{{h3_rows}}\" with h3Column \"hex\"."
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Inline GeoJSON FeatureCollection, or one {{name}} placeholder naming a canvas SQL source: an h3-query or sql-runner widget's name (offered by Add layer and wired by an edge automatically), or another map's layer id (draw the edge from that map yourself). The source's rows are read from DuckDB as they are (no UDF runs; its loading and errors show on the layer; it re-queries when the widget fetches again), and the edge from that node to this one grants access, as for a UDF. Add sql to query them ({{source}} or {{name}} reads the rows). Row layers only (geojson, h3, scatterplot, heatmap, arc, or type omitted to detect from the rows): not with tile, udf or tileUrl, nor on raster, mvt or fused-hex. Example: \"{{h3_rows}}\" with h3Column \"hex\"."
                },
                "udf": {
                  "anyOf": [
                    {
                      "description": "UDF placeholder, e.g. {{my_udf}}, {{my_udf?param=value}} or {{my_udf?param=$param_name}}. The UDF is run directly (no share token needed) and re-run when it or a referenced $param_name changes: the whole result as rows for geojson and deck-geojson layers, or per tile when tile is true (a sql then queries the tiles in view). An input in the same widget (slider, number-input, with a defaultValue) can drive it; only the UDF \u2192 widget edge is needed. Combine with sql to query the result (the tiles in view when tile is true). Mutually exclusive with tileUrl.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). UDF placeholder, e.g. {{my_udf}}, {{my_udf?param=value}} or {{my_udf?param=$param_name}}. The UDF is run directly (no share token needed) and re-run when it or a referenced $param_name changes: the whole result as rows for geojson and deck-geojson layers, or per tile when tile is true (a sql then queries the tiles in view). An input in the same widget (slider, number-input, with a defaultValue) can drive it; only the UDF \u2192 widget edge is needed. Combine with sql to query the result (the tiles in view when tile is true). Mutually exclusive with tileUrl."
                },
                "tile": {
                  "anyOf": [
                    {
                      "description": "With udf: run the UDF per XYZ tile (raster \u2192 PNG bitmaps, h3 \u2192 hexagons, geojson \u2192 vector features). Required when type is mvt and the source is a udf. Without it a raster udf layer runs once and draws one image at the bounds the run returned (`image, bounds`) or was sent (the map view at the time of the run, for a UDF with a bounds parameter; moving the map later does not run it again). Tiled layers never auto-fit and ignore the whole-result size limit.",
                      "type": "boolean"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). With udf: run the UDF per XYZ tile (raster \u2192 PNG bitmaps, h3 \u2192 hexagons, geojson \u2192 vector features). Required when type is mvt and the source is a udf. Without it a raster udf layer runs once and draws one image at the bounds the run returned (`image, bounds`) or was sent (the map view at the time of the run, for a UDF with a bounds parameter; moving the map later does not run it again). Tiled layers never auto-fit and ignore the whole-result size limit."
                },
                "pixelStride": {
                  "anyOf": [
                    {
                      "description": "Raster udf tile layers only: read every Nth pixel across and down when the tiles in view are read as rows (the layer's sql and its {{layer_id}} SQL source). 1 (the default) reads every pixel; 4 reads one pixel in 16, for queries over wide views. The tiles drawn are unchanged.",
                      "type": "integer",
                      "minimum": 1,
                      "maximum": 9007199254740991
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Raster udf tile layers only: read every Nth pixel across and down when the tiles in view are read as rows (the layer's sql and its {{layer_id}} SQL source). 1 (the default) reads every pixel; 4 reads one pixel in 16, for queries over wide views. The tiles drawn are unchanged."
                },
                "sql": {
                  "anyOf": [
                    {
                      "description": "DuckDB SQL query with {{name}} placeholders: a UDF result, or a canvas SQL source (an h3-query or sql-runner widget's name, another map's layer id) read from DuckDB with no UDF run. Rows are converted to GeoJSON for rendering. On a tiled layer (udf with tile: true, or fused-hex) the query runs once over the rows of every tile loaded in the current view, reading them as {{source}}, which takes no ?params (a udf layer may also write its own {{udf_name}}, bare or with exactly its own ?params), and runs again as the view moves (pan, zoom), the query changes or a $param changes; no tile is refetched. WHERE, computed columns, GROUP BY, aggregates, LIMIT, ORDER BY and USING SAMPLE apply to the whole view (before a fused-hex reduce); only a single SELECT (a WITH is fine) over {{source}} runs (no UNION, several statements, other UDFs or joins), and its result must keep the cell column (h3, fused-hex) or the geometry columns (vector layers). A raster udf tile layer's {{source}} is the pixels of the tiles in view, one row per pixel: its bands (one band: value; several: b1, b2, ...; a PNG, JPEG or WebP: r, g, b, a from 0 to 255), lng and lat of the pixel centre, px and py in the tile image, tile_z, tile_x and tile_y. Transparent and nodata pixels are left out; pixelStride thins them. Its result draws instead of the images: as hexagons when it has an H3 cell column (h3Column, or hex, h3, cell_id..., e.g. SELECT h3_latlng_to_cell(lat, lng, 9) AS hex, avg(value) AS value FROM {{source}} GROUP BY 1), else as GeoJSON from a geometry column (e.g. ST_MakeEnvelope) or lat and lng (points); style it with style.fillColor. mvt and tileUrl layers take no sql.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "The level's own DuckDB query, ADDED to the composite's (never replacing it): it runs first, over the level's own rows ({{source}}: its tiles in view, its udf result, or its data source), and the composite's sql then runs over its result (the composite's {{source}} reads this query's rows), as one query. Write here what only this level needs (reshape its data, e.g. cell centres as lat/lng for a scatterplot level); write what every level needs on the composite. null or unset: the level adds no query (the composite's still runs). If the composite's query fails at this level (e.g. it names a column the level lacks), the level draws this query's rows and the error names the composite's query."
                },
                "filters": {
                  "anyOf": [
                    {
                      "description": "Feature filters applied on the client: range filters on numeric properties, category filters on any property.",
                      "type": "array",
                      "items": {
                        "anyOf": [
                          {
                            "type": "object",
                            "properties": {
                              "attr": {
                                "type": "string",
                                "description": "Feature property to filter on"
                              },
                              "type": {
                                "type": "string",
                                "const": "range"
                              },
                              "min": {
                                "description": "Inclusive lower bound, or a `$param` holding one",
                                "anyOf": [
                                  {
                                    "type": "number"
                                  },
                                  {
                                    "type": "string",
                                    "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                                    "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                                  }
                                ]
                              },
                              "max": {
                                "description": "Inclusive upper bound, or a `$param` holding one",
                                "anyOf": [
                                  {
                                    "type": "number"
                                  },
                                  {
                                    "type": "string",
                                    "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                                    "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                                  }
                                ]
                              }
                            },
                            "required": [
                              "attr",
                              "type"
                            ]
                          },
                          {
                            "type": "object",
                            "properties": {
                              "attr": {
                                "type": "string",
                                "description": "Feature property to filter on"
                              },
                              "type": {
                                "type": "string",
                                "const": "categories"
                              },
                              "values": {
                                "anyOf": [
                                  {
                                    "type": "array",
                                    "items": {
                                      "anyOf": [
                                        {
                                          "type": "string"
                                        },
                                        {
                                          "type": "number"
                                        },
                                        {
                                          "type": "boolean"
                                        }
                                      ]
                                    }
                                  },
                                  {
                                    "type": "string",
                                    "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
                                    "description": "A canvas parameter reference such as `$day_min`; the filter reads its value live and is inactive while the parameter has none"
                                  }
                                ],
                                "description": "Values to keep (empty keeps every feature), or a `$param` holding the list"
                              }
                            },
                            "required": [
                              "attr",
                              "type",
                              "values"
                            ]
                          },
                          {
                            "type": "object",
                            "properties": {
                              "attr": {
                                "type": "string",
                                "description": "Feature property holding each row's time: ISO date or datetime text (no zone reads as UTC), other common date text, or an epoch number in seconds, milliseconds, microseconds or nanoseconds (told apart by size)"
                              },
                              "type": {
                                "type": "string",
                                "const": "time"
                              },
                              "min": {
                                "description": "Inclusive start of the time window: ISO date or datetime, epoch milliseconds, or a `$param` holding either",
                                "anyOf": [
                                  {
                                    "type": "number"
                                  },
                                  {
                                    "type": "string"
                                  }
                                ]
                              },
                              "max": {
                                "description": "Inclusive end of the time window: ISO date or datetime, epoch milliseconds, or a `$param` holding either",
                                "anyOf": [
                                  {
                                    "type": "number"
                                  },
                                  {
                                    "type": "string"
                                  }
                                ]
                              },
                              "playback": {
                                "description": "Open the map's time playback bar on this filter when the map loads. The bar plays one filter at a time; its clock button sets and clears this",
                                "type": "boolean"
                              },
                              "playbackOptions": {
                                "description": "The playback bar's settings for this filter, kept while the bar is closed. Every key is optional; one at its default is left out",
                                "type": "object",
                                "properties": {
                                  "mode": {
                                    "description": "How the playback bar plays: auto (default: a click on the chart shows one bar, a drag a window), window (a window of fixed width moves), point (one histogram bar at a time), cumulative (the start pinned on the first time, the end grows)",
                                    "type": "string",
                                    "enum": [
                                      "auto",
                                      "window",
                                      "point",
                                      "cumulative"
                                    ]
                                  },
                                  "skipEmpty": {
                                    "description": "Play jumps over stretches with no rows instead of crossing them at one pace (default false). Point mode always skips",
                                    "type": "boolean"
                                  },
                                  "interval": {
                                    "description": "One histogram bar's length as `<step>-<unit>`, unit one of millisecond, second, minute, hour, day, week, month, year (`1-day`, `15-minute`), aligned on the calendar of `timezone`; also what one point plays. Absent: 100 equal bars over the data's time range",
                                    "type": "string"
                                  },
                                  "timezone": {
                                    "description": "IANA time zone the bar prints times and aligns intervals in (`Europe/Paris`); default UTC",
                                    "type": "string"
                                  },
                                  "timeFormat": {
                                    "description": "Clock the bar prints times with; default 24-hour",
                                    "type": "string",
                                    "enum": [
                                      "12-hour",
                                      "24-hour"
                                    ]
                                  },
                                  "yAxis": {
                                    "description": "The playback chart's y axis; absent, it counts rows",
                                    "type": "object",
                                    "properties": {
                                      "field": {
                                        "description": "Numeric property the chart plots per bar instead of the row count",
                                        "type": "string"
                                      },
                                      "aggregation": {
                                        "description": "How the field's values in one bar combine; default average",
                                        "type": "string",
                                        "enum": [
                                          "average",
                                          "sum",
                                          "maximum",
                                          "minimum",
                                          "median",
                                          "stdev"
                                        ]
                                      },
                                      "fit": {
                                        "description": "Fit the y range to the values instead of starting at 0 (default false)",
                                        "type": "boolean"
                                      }
                                    }
                                  },
                                  "collapsed": {
                                    "description": "The playback bar shows as one slim row, without its chart (default false); the chevron on the bar sets and clears this",
                                    "type": "boolean"
                                  },
                                  "speed": {
                                    "description": "Speed multiplier play runs at, any number above 0 (default 1)",
                                    "type": "number"
                                  }
                                }
                              }
                            },
                            "required": [
                              "attr",
                              "type"
                            ]
                          }
                        ]
                      }
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "The level's own feature filters, ADDED to the composite's: a row draws only when it passes both. null or unset: none of its own (the composite's still apply). Unlike the composite's filters, which are skipped at a level whose rows lack their column, a level's own filter always applies."
                },
                "geometryColumn": {
                  "anyOf": [
                    {
                      "description": "Column containing the geometry: GeoJSON strings (use ST_AsGeoJSON in SQL), GeoJSON objects, or WKB blobs as stored by GeoDataFrame outputs. Defaults to 'geometry'.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column containing the geometry: GeoJSON strings (use ST_AsGeoJSON in SQL), GeoJSON objects, or WKB blobs as stored by GeoDataFrame outputs. Defaults to 'geometry'."
                },
                "h3Column": {
                  "anyOf": [
                    {
                      "description": "Column containing H3 hex indexes (h3 layer type). Auto-detected from common names (hex, h3, ...) when omitted.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column containing H3 hex indexes (h3 layer type). Auto-detected from common names (hex, h3, ...) when omitted."
                },
                "latColumn": {
                  "anyOf": [
                    {
                      "description": "Column for latitude (point data). Defaults to 'lat'.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for latitude (point data). Defaults to 'lat'."
                },
                "lngColumn": {
                  "anyOf": [
                    {
                      "description": "Column for longitude (point data). Defaults to 'lng'.",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for longitude (point data). Defaults to 'lng'."
                },
                "startLatColumn": {
                  "anyOf": [
                    {
                      "description": "Column for the arc start latitude (arc layer type).",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for the arc start latitude (arc layer type)."
                },
                "startLngColumn": {
                  "anyOf": [
                    {
                      "description": "Column for the arc start longitude (arc layer type).",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for the arc start longitude (arc layer type)."
                },
                "endLatColumn": {
                  "anyOf": [
                    {
                      "description": "Column for the arc end latitude (arc layer type).",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for the arc end latitude (arc layer type)."
                },
                "endLngColumn": {
                  "anyOf": [
                    {
                      "description": "Column for the arc end longitude (arc layer type).",
                      "type": "string"
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Column for the arc end longitude (arc layer type)."
                },
                "tooltip": {
                  "anyOf": [
                    {
                      "description": "Show tooltip on hover. true = all properties, string[] = specific properties. Off for data rows when unset. A fused-hex overview cell always shows its hover (cell, rows, rows in window) unless this is false.",
                      "anyOf": [
                        {
                          "type": "boolean"
                        },
                        {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        }
                      ]
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Show tooltip on hover. true = all properties, string[] = specific properties. Off for data rows when unset. A fused-hex overview cell always shows its hover (cell, rows, rows in window) unless this is false."
                },
                "legend": {
                  "anyOf": [
                    {
                      "description": "Show color legend for this layer. true = auto title (the layer's name), {title} = custom title; unset or false: none. It shows fillColor's scale when fillColor is data-driven, else lineColor's when fillColor is unset and lineColor is data-driven; a single-colour fillColor shows none.",
                      "anyOf": [
                        {
                          "type": "boolean"
                        },
                        {
                          "type": "object",
                          "properties": {
                            "title": {
                              "type": "string"
                            }
                          }
                        }
                      ]
                    },
                    {
                      "type": "null"
                    }
                  ],
                  "description": "At this level, replaces the composite's value (null unsets it here; leave it out to use the composite's). Show color legend for this layer. true = auto title (the layer's name), {title} = custom title; unset or false: none. It shows fillColor's scale when fillColor is data-driven, else lineColor's when fillColor is unset and lineColor is data-driven; a single-colour fillColor shows none."
                },
                "id": {
                  "description": "The level's stable id: unique within the composite, letters, digits, _ and - only (e.g. \"z4\"). The map keeps a level's tiles and on-screen state by it, so removing or reordering levels never draws the wrong one; without it a level is known by its position in levels.",
                  "type": "string"
                },
                "type": {
                  "description": "The level's layer type: any layer type but composite and imagery, read and drawn exactly as a layer of that type (fused-hex, fused-bbox, geojson, scatterplot, h3, heatmap, arc, mvt, raster, deck-geojson), fed by that type's own data keys (source, udf with tile, data, sql, tileUrl). Unset: fused-hex when the level (or the composite) names a source path or endpoint; otherwise detected from the data, as for a layer without a type.",
                  "type": "string",
                  "enum": [
                    "mvt",
                    "raster",
                    "geojson",
                    "h3",
                    "heatmap",
                    "arc",
                    "scatterplot",
                    "deck-geojson",
                    "fused-hex",
                    "fused-bbox"
                  ]
                },
                "name": {
                  "description": "Display name of the level in the sidebar, e.g. 'res 7'. The layer keeps the composite's name.",
                  "type": "string"
                },
                "minZoom": {
                  "description": "Map zoom the level starts at (inclusive). Unset: from zoom 0. The level draws while minZoom <= map zoom < maxZoom; a tiled level's tiles start at floor(minZoom).",
                  "type": "number",
                  "minimum": 0,
                  "maximum": 24
                },
                "maxZoom": {
                  "description": "Map zoom the level ends at (exclusive): the next level usually starts here. Unset: no upper end. For a tiled level also the deepest zoom its tiles are requested at; past it they draw enlarged.",
                  "type": "number",
                  "minimum": 0,
                  "maximum": 24
                },
                "source": {
                  "description": "fused-hex and fused-bbox levels: the level's indexed dataset, as that layer's `source`: usually {path: \"s3://bucket/indexed/res7/\"}. path and endpoint are always the level's own (never inherited); every other key merges over the composite's `source` (options shared by every level, such as variables, loader, timeColumn, reduce, limit), a level's value replacing it and null unsetting it. `overview` is ignored (the coarser levels play that role).",
                  "anyOf": [
                    {
                      "type": "object",
                      "properties": {
                        "dateMin": {
                          "anyOf": [
                            {
                              "description": "Inclusive start of the time window (ISO date or datetime).",
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Inclusive start of the time window (ISO date or datetime)."
                        },
                        "dateMax": {
                          "anyOf": [
                            {
                              "description": "Inclusive end of the time window (ISO date or datetime).",
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Inclusive end of the time window (ISO date or datetime)."
                        },
                        "variables": {
                          "anyOf": [
                            {
                              "description": "Measurement columns to fetch. Defaults to the attributes the style, tooltip and filters name, or every column when none do.",
                              "type": "array",
                              "items": {
                                "type": "string"
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Measurement columns to fetch. Defaults to the attributes the style, tooltip and filters name, or every column when none do."
                        },
                        "reduce": {
                          "anyOf": [
                            {
                              "description": "How each hex's rows across the time window collapse to one value: latest (default) or first keep one time step; mean, min, max and sum aggregate every numeric variable and add count, date_min and date_max. Ignored while the layer's time filter on its time column holds one instant (time playback, experimental): the layer then draws that time step.",
                              "type": "string",
                              "enum": [
                                "latest",
                                "first",
                                "mean",
                                "min",
                                "max",
                                "sum"
                              ]
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). How each hex's rows across the time window collapse to one value: latest (default) or first keep one time step; mean, min, max and sum aggregate every numeric variable and add count, date_min and date_max. Ignored while the layer's time filter on its time column holds one instant (time playback, experimental): the layer then draws that time step."
                        },
                        "hour": {
                          "anyOf": [
                            {
                              "description": "Datasets with an `hour` column only: keep rows for this hour of the day before reducing.",
                              "type": "integer",
                              "minimum": 0,
                              "maximum": 23
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Datasets with an `hour` column only: keep rows for this hour of the day before reducing."
                        },
                        "timeColumn": {
                          "anyOf": [
                            {
                              "description": "Column holding each row's time, used to order rows for latest/first and, with time playback (experimental), the column a time filter plays the layer's time steps on. Set it for datasets with a time column.",
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Column holding each row's time, used to order rows for latest/first and, with time playback (experimental), the column a time filter plays the layer's time steps on. Set it for datasets with a time column."
                        },
                        "limit": {
                          "anyOf": [
                            {
                              "description": "Server row cap per tile request (the endpoint's `limit`)",
                              "type": "integer",
                              "exclusiveMinimum": 0,
                              "maximum": 9007199254740991
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Server row cap per tile request (the endpoint's `limit`)"
                        },
                        "maxRowGroups": {
                          "anyOf": [
                            {
                              "description": "Server row group cap per tile request (`max_row_groups`)",
                              "type": "integer",
                              "exclusiveMinimum": 0,
                              "maximum": 9007199254740991
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Server row group cap per tile request (`max_row_groups`)"
                        },
                        "overview": {
                          "anyOf": [
                            {
                              "type": "object",
                              "properties": {
                                "minZoom": {
                                  "description": "The overview needs the layer's zoom floor above this (default 3). It draws at every zoom below the floor, where row tiles start.",
                                  "type": "integer",
                                  "minimum": 0,
                                  "maximum": 9007199254740991
                                },
                                "extent": {
                                  "description": "[west, south, east, north] the overview looks up files in, with west < east (boxes crossing the antimeridian are not supported). Row tiles are also confined to it: none are requested outside it. Cells are drawn only inside it, in the overview and in rows, by cell centre. Defaults to the whole world.",
                                  "type": "array",
                                  "items": [
                                    {
                                      "type": "number"
                                    },
                                    {
                                      "type": "number"
                                    },
                                    {
                                      "type": "number"
                                    },
                                    {
                                      "type": "number"
                                    }
                                  ]
                                },
                                "chunkMinZoom": {},
                                "mode": {},
                                "statistic": {},
                                "attr": {},
                                "resolution": {}
                              },
                              "description": "Zoomed-out view below the layer's zoom floor, drawn from one request, so `overview: {}` is all it takes. Each cell is a file's H3 cell (file level) or, when the location was partitioned chunk-aligned (fused.h3.partition with chunk_res_offset) and has at most 100,000 distinct chunk cells, one row-group chunk (chunk level). The server picks the level. Default at both levels: cells fill light by row count with grey outlines, not coloured by the layer's colour. Cells carry only their row counts, never column values, at either level. Hovering a cell shows it, its row count and the rows the current date window reads. Available for a catalog `dataset` and /h3/query. style.overview overrides the colours."
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here)."
                        },
                        "loader": {
                          "anyOf": [
                            {
                              "description": "How each tile's row groups are read. auto (the default) reads them in the browser where the viewer can (a signed-in viewer with an execution environment, on the client's own server), and otherwise, or when the browser fails to read a tile before its first page (the plan is refused, the loader cannot start, storage fails; once the browser cannot read at all every tile is), through the regional reader service when the client is configured with one, then the server. A failure after a tile's first page stands as that tile's error. server has the server read them and answer Parquet pages. browser reads the row groups from object storage in the browser, from a plan (format=browser) that the regional reader answers when the client is configured with one, else the server (/h3/query only); it does not fall back to the server on failure, but a viewer without a token or execution environment (so no plan request, e.g. a share link) reads through the server. reader sends the query to the regional reader service (fast path for read-only Parquet pages) when the client is configured with one, and falls back to server when it is not configured or refuses the request. A catalog dataset (source.dataset, or a /catalog/hex/{name}/query endpoint) can be read in the browser only when the client is configured with a regional reader, which plans it; without one, auto and browser both read it through the regional reader, then the server.",
                              "type": "string",
                              "enum": [
                                "auto",
                                "server",
                                "browser",
                                "reader"
                              ]
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). How each tile's row groups are read. auto (the default) reads them in the browser where the viewer can (a signed-in viewer with an execution environment, on the client's own server), and otherwise, or when the browser fails to read a tile before its first page (the plan is refused, the loader cannot start, storage fails; once the browser cannot read at all every tile is), through the regional reader service when the client is configured with one, then the server. A failure after a tile's first page stands as that tile's error. server has the server read them and answer Parquet pages. browser reads the row groups from object storage in the browser, from a plan (format=browser) that the regional reader answers when the client is configured with one, else the server (/h3/query only); it does not fall back to the server on failure, but a viewer without a token or execution environment (so no plan request, e.g. a share link) reads through the server. reader sends the query to the regional reader service (fast path for read-only Parquet pages) when the client is configured with one, and falls back to server when it is not configured or refuses the request. A catalog dataset (source.dataset, or a /catalog/hex/{name}/query endpoint) can be read in the browser only when the client is configured with a regional reader, which plans it; without one, auto and browser both read it through the regional reader, then the server."
                        },
                        "maxChunks": {
                          "anyOf": [
                            {
                              "description": "Browser and auto loaders only: most chunks (storage range requests) the browser may fetch for one tile page. Defaults to 1000. With auto, a tile whose plan is over the limit before its first page is read through the regional reader or the server instead; with browser, it is not loaded and the layer shows a warning naming the value to set here.",
                              "type": "integer",
                              "exclusiveMinimum": 0,
                              "maximum": 9007199254740991
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Merged over the composite's source.<key> (null unsets it here). Browser and auto loaders only: most chunks (storage range requests) the browser may fetch for one tile page. Defaults to 1000. With auto, a tile whose plan is over the limit before its first page is read through the regional reader or the server instead; with browser, it is not loaded and the layer shows a warning naming the value to set here."
                        },
                        "path": {
                          "description": "Indexed dataset location, e.g. s3://bucket/indexed/data/. Sets the endpoint to /h3/query when none is given. Needs the layer's h3Column (the location's indexed space column, 'hex' for what fused.h3.partition writes). The folder must be hex-sorted H3 parquet that fused.h3.partition wrote and fused.h3.index registered for your team (run partition, then index; pass chunk_res_offset to partition for the chunk-level overview). Use either path or dataset.",
                          "type": "string"
                        },
                        "endpoint": {
                          "description": "Bbox query endpoint on a Fused server: a full URL or a path relative to the current server root. Supported: /h3/query and /catalog/hex/{name}/query. Defaults to the catalog query of `dataset` when it is set, else /h3/query when path is set.",
                          "type": "string"
                        },
                        "dataset": {
                          "description": "Name of a shared catalog hex dataset (the names fused.catalog.hex.list() returns, e.g. era5_daily). Sets the endpoint to /catalog/hex/{name}/query when none is given. Needs the layer's h3Column (the dataset's indexed space column). Use either dataset or path.",
                          "type": "string"
                        }
                      }
                    },
                    {
                      "type": "null"
                    }
                  ]
                },
                "style": {
                  "description": "Overrides of the composite's style at this level, merged over it key by key (nested blocks such as overview one level deeper); a fillColor or lineColor given here replaces the composite's whole (e.g. a categorical fill on the finest level); null on a key unsets the composite's value here (elevationAttr: null: not extruded by attribute at this level); style: null drops the composite's style at this level.",
                  "anyOf": [
                    {
                      "type": "object",
                      "properties": {
                        "fillColor": {
                          "anyOf": [
                            {
                              "description": "Fill color (source colour for arc, weight attr for heatmap): [r,g,b] or [r,g,b,a] array, CSS string, or data-driven {type:\"continuous\", attr, domain?:[min,max], palette?, steps?, reverse?, nullColor?, scaleType?:\"quantize\"|\"quantile\"} | {type:\"categorical\", attr, colors?:{value:\"#hex\"}, palette?, nullColor?} | per-row {type:\"rgb\", attr} (a column holding the colour of each row: [r,g,b(,a)] list, \"#hex\"/\"rgb()\" text or 0xRRGGBB integer) or {type:\"rgb\", r, g, b, a?} (channel columns 0-255; a may be a number). See the component description for palette names.",
                              "properties": {
                                "palette": {
                                  "$ref": "#/$defs/fusedMapPalette"
                                }
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Fill color (source colour for arc, weight attr for heatmap): [r,g,b] or [r,g,b,a] array, CSS string, or data-driven {type:\"continuous\", attr, domain?:[min,max], palette?, steps?, reverse?, nullColor?, scaleType?:\"quantize\"|\"quantile\"} | {type:\"categorical\", attr, colors?:{value:\"#hex\"}, palette?, nullColor?} | per-row {type:\"rgb\", attr} (a column holding the colour of each row: [r,g,b(,a)] list, \"#hex\"/\"rgb()\" text or 0xRRGGBB integer) or {type:\"rgb\", r, g, b, a?} (channel columns 0-255; a may be a number). See the component description for palette names."
                        },
                        "lineColor": {
                          "anyOf": [
                            {
                              "description": "Stroke color (target colour for arc): [r,g,b] or [r,g,b,a] array, CSS string, or the same data-driven {type:\"continuous\"|\"categorical\"|\"rgb\", ...} object as fillColor. Shapes, hexagons and points draw no outline by default: setting lineColor or lineWidth turns it on.",
                              "properties": {
                                "palette": {
                                  "$ref": "#/$defs/fusedMapPalette"
                                }
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Stroke color (target colour for arc): [r,g,b] or [r,g,b,a] array, CSS string, or the same data-driven {type:\"continuous\"|\"categorical\"|\"rgb\", ...} object as fillColor. Shapes, hexagons and points draw no outline by default: setting lineColor or lineWidth turns it on."
                        },
                        "lineWidth": {
                          "anyOf": [
                            {
                              "description": "Stroke width in pixels. Shapes, hexagons and points draw no outline unless lineColor or lineWidth is set; 0 turns a configured outline off. Line features of a geojson layer always draw.",
                              "type": "number"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Stroke width in pixels. Shapes, hexagons and points draw no outline unless lineColor or lineWidth is set; 0 turns a configured outline off. Line features of a geojson layer always draw."
                        },
                        "opacity": {
                          "anyOf": [
                            {
                              "description": "Layer opacity 0-1",
                              "type": "number",
                              "minimum": 0,
                              "maximum": 1
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Layer opacity 0-1"
                        },
                        "pointRadius": {
                          "anyOf": [
                            {
                              "description": "Circle radius for point features",
                              "type": "number"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Circle radius for point features"
                        },
                        "minPixels": {
                          "anyOf": [
                            {
                              "description": "Smallest width on screen, in pixels, of a polygon or an H3 cell. A shape keeps its real geometry until it would draw smaller, then stays this wide about its own centre (and may overlap its neighbours), so it still shows zoomed all the way out, as a stroke and a point do. Defaults to 2; 0 lets shapes shrink with the map. Not applied to extruded shapes.",
                              "type": "number",
                              "minimum": 0
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Smallest width on screen, in pixels, of a polygon or an H3 cell. A shape keeps its real geometry until it would draw smaller, then stays this wide about its own centre (and may overlap its neighbours), so it still shows zoomed all the way out, as a stroke and a point do. Defaults to 2; 0 lets shapes shrink with the map. Not applied to extruded shapes."
                        },
                        "coverage": {
                          "anyOf": [
                            {
                              "description": "H3 hex coverage 0-1 (1 = no gap, 0.8 = small gaps). Defaults to 1 for fused-hex layers, 0.9 for other hex layers.",
                              "type": "number",
                              "minimum": 0,
                              "maximum": 1
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "H3 hex coverage 0-1 (1 = no gap, 0.8 = small gaps). Defaults to 1 for fused-hex layers, 0.9 for other hex layers."
                        },
                        "coverageAttr": {
                          "anyOf": [
                            {
                              "description": "Hex layers (h3, fused-hex): numeric column that sizes each cell. Its value is mapped from coverageDomain onto a size factor in coverageRange, and the cell draws at coverage times that factor, so coverage stays the largest size. A cell with no value draws at the low end. Unset: every cell draws at coverage.",
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Hex layers (h3, fused-hex): numeric column that sizes each cell. Its value is mapped from coverageDomain onto a size factor in coverageRange, and the cell draws at coverage times that factor, so coverage stays the largest size. A cell with no value draws at the low end. Unset: every cell draws at coverage."
                        },
                        "coverageDomain": {
                          "anyOf": [
                            {
                              "description": "Values of coverageAttr mapped from, [low, high]: low draws at coverageRange[0], high at coverageRange[1], values between scale linearly and values outside clamp to the nearer end. Defaults to [0, 1], so set it to the column's range (e.g. [0, 500]).",
                              "minItems": 2,
                              "maxItems": 2,
                              "type": "array",
                              "items": {
                                "type": "number"
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Values of coverageAttr mapped from, [low, high]: low draws at coverageRange[0], high at coverageRange[1], values between scale linearly and values outside clamp to the nearer end. Defaults to [0, 1], so set it to the column's range (e.g. [0, 500])."
                        },
                        "coverageRange": {
                          "anyOf": [
                            {
                              "description": "Size factors 0-1 that coverageDomain maps to, [low, high], each times coverage. Defaults to [0, 1]; [0.2, 1] keeps the smallest cells visible.",
                              "minItems": 2,
                              "maxItems": 2,
                              "type": "array",
                              "items": {
                                "type": "number",
                                "minimum": 0,
                                "maximum": 1
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Size factors 0-1 that coverageDomain maps to, [low, high], each times coverage. Defaults to [0, 1]; [0.2, 1] keeps the smallest cells visible."
                        },
                        "extruded": {
                          "anyOf": [
                            {
                              "description": "Enable 3D extrusion (h3, fused-hex, geojson, deck-geojson, mvt)",
                              "type": "boolean"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Enable 3D extrusion (h3, fused-hex, geojson, deck-geojson, mvt)"
                        },
                        "elevationAttr": {
                          "anyOf": [
                            {
                              "description": "Feature property to use for extrusion height",
                              "type": "string"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Feature property to use for extrusion height"
                        },
                        "elevationScale": {
                          "anyOf": [
                            {
                              "description": "Multiplier for extrusion height values",
                              "type": "number"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Multiplier for extrusion height values"
                        },
                        "labels": {
                          "anyOf": [
                            {
                              "description": "Text labels drawn next to every point, always shown (not on hover), as kepler.gl's point layer Labels: one entry per label, each showing one column's value, e.g. [{field: \"name\"}, {field: \"score\", position: \"bottom\", size: 14}]. Points only (Point and MultiPoint features of scatterplot, geojson, deck-geojson, mvt and fused-bbox layers; polygons and lines get none). Labels sharing a position stack instead of overlapping. A label hides with its point (filters, time playback, the layer hidden) and follows the layer's opacity. Unset or []: no labels.",
                              "type": "array",
                              "items": {
                                "type": "object",
                                "properties": {
                                  "field": {
                                    "type": "string",
                                    "description": "Column whose value each point shows as text. A point with no value (null, empty) shows none; a column the rows lack shows nothing."
                                  },
                                  "color": {
                                    "description": "Text colour: [r,g,b] or [r,g,b,a] array or CSS string. Unset: follows the basemap, white [255,255,255] on a dark one and near-black [20,20,20] on a light one.",
                                    "anyOf": [
                                      {
                                        "minItems": 3,
                                        "maxItems": 4,
                                        "type": "array",
                                        "items": {
                                          "type": "number",
                                          "minimum": 0,
                                          "maximum": 255
                                        }
                                      },
                                      {
                                        "type": "string"
                                      }
                                    ]
                                  },
                                  "size": {
                                    "description": "Font size 1-100 (default 18), drawn at two thirds of it in pixels, as kepler.gl does.",
                                    "type": "number",
                                    "minimum": 1,
                                    "maximum": 100
                                  },
                                  "weight": {
                                    "description": "Font weight 100-900 (default 400).",
                                    "type": "number",
                                    "minimum": 100,
                                    "maximum": 900
                                  },
                                  "outlineWidth": {
                                    "description": "Width of the text's outline, 0-1 (default 0: no outline).",
                                    "type": "number",
                                    "minimum": 0,
                                    "maximum": 1
                                  },
                                  "outlineColor": {
                                    "description": "Outline colour once outlineWidth is above 0. Unset: contrasts with the default text, near-black on a dark basemap and white on a light one.",
                                    "anyOf": [
                                      {
                                        "minItems": 3,
                                        "maxItems": 4,
                                        "type": "array",
                                        "items": {
                                          "type": "number",
                                          "minimum": 0,
                                          "maximum": 255
                                        }
                                      },
                                      {
                                        "type": "string"
                                      }
                                    ]
                                  },
                                  "background": {
                                    "description": "Draw a box behind the text (default false).",
                                    "type": "boolean"
                                  },
                                  "backgroundColor": {
                                    "description": "The box's colour when background is on. Unset: contrasts with the default text, near-black on a dark basemap and white on a light one.",
                                    "anyOf": [
                                      {
                                        "minItems": 3,
                                        "maxItems": 4,
                                        "type": "array",
                                        "items": {
                                          "type": "number",
                                          "minimum": 0,
                                          "maximum": 255
                                        }
                                      },
                                      {
                                        "type": "string"
                                      }
                                    ]
                                  },
                                  "position": {
                                    "description": "Where the text sits around its point: \"top-left\", \"top\", \"top-right\", \"left\", \"center\", \"right\" (default), \"bottom-left\", \"bottom\" or \"bottom-right\". Off-centre text keeps clear of the point's radius.",
                                    "type": "string",
                                    "enum": [
                                      "top-left",
                                      "top",
                                      "top-right",
                                      "left",
                                      "center",
                                      "right",
                                      "bottom-left",
                                      "bottom",
                                      "bottom-right"
                                    ]
                                  },
                                  "rotationField": {
                                    "description": "Numeric column holding each label's rotation in degrees, counter-clockwise. Unset: no rotation.",
                                    "type": "string"
                                  }
                                },
                                "required": [
                                  "field"
                                ]
                              }
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "Text labels drawn next to every point, always shown (not on hover), as kepler.gl's point layer Labels: one entry per label, each showing one column's value, e.g. [{field: \"name\"}, {field: \"score\", position: \"bottom\", size: 14}]. Points only (Point and MultiPoint features of scatterplot, geojson, deck-geojson, mvt and fused-bbox layers; polygons and lines get none). Labels sharing a position stack instead of overlapping. A label hides with its point (filters, time playback, the layer hidden) and follows the layer's opacity. Unset or []: no labels."
                        },
                        "hideOverlappingLabels": {
                          "anyOf": [
                            {
                              "description": "With labels: hide a point's labels where they would overlap another point's labels on this layer; a point's labels show or hide together (default false: every label draws).",
                              "type": "boolean"
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "With labels: hide a point's labels where they would overlap another point's labels on this layer; a point's labels show or hide together (default false: every label draws)."
                        },
                        "overview": {
                          "anyOf": [
                            {
                              "description": "fused-hex only, optional: overrides how the overview cells (source.overview) draw; leave it out for the defaults, which need no setting. Defaults, at both levels: light fill by row count at opacity 0.35, no outline (set lineWidth for #afafaf outlines), not coloured by the layer's colour. Cells carry only row counts (row_count_total, row_count_window), so a colour can only be data-driven by those; hovering a cell shows it and its row counts. Example: {fillColor: [255, 140, 0], opacity: 0.5, lineWidth: 0}. null clears a configured block (a layer switched out of fused-hex).",
                              "anyOf": [
                                {
                                  "type": "object",
                                  "properties": {
                                    "fillColor": {
                                      "description": "Unset or \"auto\": a light fill by row_count_total at both levels, so the overview does not read as data coloured by a column. A single colour fills the cells; null draws no fill; \"inherit\" takes the layer's fillColor (a single colour is used as is; a data-driven one falls back to the row-count fill, since cells carry no column values); or a data-driven {type:\"continuous\"|\"categorical\", attr, ...} over the only cell properties: row_count_total (rows in the cell's files or chunk) and row_count_window (rows the current date window reads). Any other attr falls back to the row-count fill."
                                    },
                                    "opacity": {
                                      "description": "Opacity 0-1 of the overview cells, fill and outline alike. Defaults to 0.35; with fillColor \"inherit\" of a single colour at the chunk level, the layer's own opacity.",
                                      "type": "number",
                                      "minimum": 0,
                                      "maximum": 1
                                    },
                                    "lineColor": {
                                      "description": "Colour of the outline once lineWidth is set. Unset or \"auto\": #afafaf at both levels. A single colour; \"inherit\" takes the layer's lineColor (a data-driven one falls back to #afafaf); or a data-driven {type:\"continuous\"|\"categorical\", attr, ...} over the same cell properties as fillColor."
                                    },
                                    "lineWidth": {
                                      "description": "Overview cell stroke width in pixels. Defaults to 0 at both levels (no outline): set it to outline the cells.",
                                      "type": "number",
                                      "minimum": 0
                                    },
                                    "coverage": {
                                      "description": "Overview cell coverage, 0\u20131. Defaults to 1.",
                                      "type": "number",
                                      "minimum": 0,
                                      "maximum": 1
                                    },
                                    "stat": {
                                      "description": "No longer used and ignored: overview cells carry no column statistics. Accepted so saved configs that set it still load.",
                                      "type": "string",
                                      "enum": [
                                        "max",
                                        "min"
                                      ]
                                    }
                                  }
                                },
                                {
                                  "type": "null"
                                }
                              ]
                            },
                            {
                              "type": "null"
                            }
                          ],
                          "description": "fused-hex only, optional: overrides how the overview cells (source.overview) draw; leave it out for the defaults, which need no setting. Defaults, at both levels: light fill by row count at opacity 0.35, no outline (set lineWidth for #afafaf outlines), not coloured by the layer's colour. Cells carry only row counts (row_count_total, row_count_window), so a colour can only be data-driven by those; hovering a cell shows it and its row counts. Example: {fillColor: [255, 140, 0], opacity: 0.5, lineWidth: 0}. null clears a configured block (a layer switched out of fused-hex)."
                        }
                      }
                    },
                    {
                      "type": "null"
                    }
                  ]
                },
                "visible": {
                  "description": "Not a level key: set it on the composite, which applies it at every level. A level's is ignored (the sidebar says so)."
                },
                "visibleMinZoom": {
                  "description": "Not a level key: set it on the composite, which applies it at every level. A level's is ignored (the sidebar says so)."
                },
                "visibleMaxZoom": {
                  "description": "Not a level key: set it on the composite, which applies it at every level. A level's is ignored (the sidebar says so)."
                }
              },
              "description": "One level of a composite layer: a layer of its own (any type but composite) bound to a map zoom range (minZoom, maxZoom). It may set any layer key (type, source, udf, tile, data, sql, tileUrl, sourceLayer, filters, style, tooltip, legend, columns, ...) that differs from the composite's defaults at this level."
            }
          }
        },
        "required": [
          "id"
        ]
      }
    },
    "showControls": {
      "default": true,
      "description": "Show the zoom (+/-) buttons; the corner is controlsPosition",
      "type": "boolean"
    },
    "showScale": {
      "default": true,
      "description": "Show the scale bar; the corner is scalePosition",
      "type": "boolean"
    },
    "showCoordinates": {
      "default": true,
      "description": "Show the map centre's latitude, longitude and zoom (a click copies them); the corner is coordinatesPosition. In a shared corner it sits under the scale bar.",
      "type": "boolean"
    },
    "showSearch": {
      "default": true,
      "description": "Show a geocoder search (in the corner searchPosition sets, top-right by default), which accepts place names, \"lat, lng\" pairs, H3 cell IDs.",
      "type": "boolean"
    },
    "showBasemapSwitcher": {
      "default": true,
      "description": "Offer the basemap choice (the basemap catalog, with thumbnails and a search): the sidebar's Base map tab, or a floating toggle when showSidebar is false",
      "type": "boolean"
    },
    "showLegend": {
      "default": true,
      "description": "Show color legend for layers with data-driven colors",
      "type": "boolean"
    },
    "showTooltip": {
      "default": true,
      "description": "Map-level switch for the hover and pinned (click) tooltip cards: false turns them off for every layer, true leaves each layer's own `tooltip` setting in charge. A `$param` reference (e.g. \"$show_tips\") is read live, so a page can turn the cards on and off with fused.params.set(\"show_tips\", false) without reloading the map; turning them off closes any open card. The sidebar Tooltip switch writes the bound param (off: false, on: true), so the page can follow with fused.params.onChange. hoverParam, clickParam and selectParam keep working while the cards are off.",
      "anyOf": [
        {
          "type": "boolean"
        },
        {
          "type": "string",
          "pattern": "^\\$[a-zA-Z_][a-zA-Z0-9_]*$",
          "description": "A canvas parameter reference such as `$show_tips`, read live: tooltips are off while it holds false, \"false\", 0, \"0\" or \"\", and on for any other value or while it has none"
        }
      ]
    },
    "showLayerPanel": {
      "default": true,
      "description": "Show the floating layer panel for toggling visibility and opacity, with the sidebar on or off (the sidebar's Settings tab has a Layer panel switch for it). On by default.",
      "type": "boolean"
    },
    "showSidebar": {
      "default": true,
      "description": "Show the sidebar toggle for editing layer style, filters and SQL at runtime. On your own canvas the edits are written into this config as you make them (undo with Cmd/Ctrl+Z in the sidebar or the code editor); elsewhere they are runtime overrides you can copy into the config.",
      "type": "boolean"
    },
    "searchPosition": {
      "default": "top-right",
      "description": "Corner the place search (showSearch) sits in; in a bottom corner its results open above the box.",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "basemapSwitcherPosition": {
      "default": "top-left",
      "description": "Corner the floating basemap toggle (showBasemapSwitcher) sits in. Only used when showSidebar is false: with the sidebar on, the basemap choice is its Base map tab.",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "layerPanelPosition": {
      "default": "top-left",
      "description": "Corner the floating layer panel (showLayerPanel) sits in.",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "legendPosition": {
      "default": "bottom-right",
      "description": "Corner the legend (showLegend) sits in.",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "controlsPosition": {
      "default": "bottom-left",
      "description": "Corner the zoom buttons (showControls) sit in. The scale bar (scalePosition) and the coordinates readout (coordinatesPosition) follow it unless they set their own corner, so setting only this moves all three. Controls sharing a corner stack away from it in a fixed order: zoom buttons, scale bar, coordinates readout; then, past those, the other floating controls placed there by the *Position props (sidebar toggle, search, layer panel, basemap switcher, legend, reset view, clear selection). Their panels open towards the middle of the map. The sidebar toggle, reset view and clear selection buttons always sit top-left.",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "scalePosition": {
      "description": "Corner the scale bar (showScale) sits in. Unset: the same corner as the zoom buttons (controlsPosition).",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "coordinatesPosition": {
      "description": "Corner the coordinates readout (showCoordinates) sits in. Unset: the same corner as the zoom buttons (controlsPosition).",
      "type": "string",
      "enum": [
        "top-left",
        "top-right",
        "bottom-left",
        "bottom-right"
      ]
    },
    "debug": {
      "description": "Debug aids for the map's tile layers, all off by default. The sidebar's Settings \u2192 Debug switches write them.",
      "type": "object",
      "properties": {
        "showTileTimings": {
          "default": false,
          "description": "Debug view for tile layers: overlay load time over each tile (in red when it failed). Hovering an outlined tile shows where the time went (server startup and cold start, compute, serialize, network) and a failed tile's error. The sidebar's Settings \u2192 Debug \u2192 Tile timings switch writes it. To read tile performance as text, use logTileResults.",
          "type": "boolean"
        },
        "logTileResults": {
          "default": false,
          "description": "Write a line to the widget's runtime log for every tile a tile layer loads: the layer, the tile's z/x/y, its load time and, where the server reports it, the timing split (startup, cold start, compute, cached). The log keeps only its latest 50 entries, so turn this on to read tile performance and off again when done. Failed tiles are always logged with their error.",
          "type": "boolean"
        }
      }
    },
    "param": {
      "description": "Canvas parameter name to sync viewport bounds [west, south, east, north]",
      "type": "string"
    },
    "autoSend": {
      "default": false,
      "description": "Automatically send bounds on pan/zoom",
      "type": "boolean"
    },
    "autoSendDebounceMs": {
      "default": 600,
      "description": "Debounce ms for auto-send (0 = send on every move)",
      "type": "number"
    },
    "clickParam": {
      "description": "Canvas parameter that receives the properties of the last clicked feature",
      "type": "string"
    },
    "hoverParam": {
      "description": "Canvas parameter that receives the properties of the feature under the cursor, in the same shape as clickParam (only the layer's tooltip fields when it lists them). Sent at most once per animation frame and only when the hovered feature changes; a new feature is not sent while the map is dragged. Cleared (removed, like fused.params.set(name, null)) when the cursor leaves every feature. Session state: not saved with the canvas.",
      "type": "string"
    },
    "selectParam": {
      "description": "Canvas parameter that receives the current selection: shift+drag draws a box (the map dims outside it), shift+click toggles one feature, Escape or a plain click on the map clears. Value: { layer, key, ids, count, bbox, mode, truncated }. Session state: not saved with the canvas. bbox is the [west, south, east, north] envelope of the drawn box (null for click selections) and is the selection for a box: filter rows by it. ids are the `selectKey` values of every feature drawn in the box, with no cap; truncated is always false. Another widget or an HTML page can write it too: null or an empty selection ({ mode: \"none\" } or { ids: [], bbox: null }) clears the outline and dimming, and { bbox: [west, south, east, north] } draws that box (its ids are not re-picked; west must be less than east). Only nodes wired to the map by an edge in either direction (or the page it is embedded in) are heard, and only writes made while the map is mounted. Ids without a bbox do not change what the map shows.",
      "type": "string"
    },
    "sourceParam": {
      "description": "Canvas parameter that signals when a layer's `{{layer_id}}` rows change, so a page can re-query instead of polling. Value: { [sourceName]: { version, loading, rows, error, tiles?, level?, band? } }, one entry per published source: each layer id, and for a composite layer both `id` and `id_drawn`. Re-run fused.query when version changes (compare with !==, not >). version is 0 while the source has no rows, loading is true while newer rows are built, rows is the row count when known (else null), error is the last build error. A tiled layer's view source (fused-hex, h3 udf tiles) and a composite's two sources add tiles: the number of tiles in view the rows come from. A composite's two sources add level (index in `levels` of the level on screen, null when none) and band ([minZoom, maxZoom] of that level, null for an open end). tiles, level and band change together with the rows they describe. Session state: not saved with the canvas.",
      "type": "string"
    },
    "playbackParam": {
      "description": "Canvas parameter that receives the time playback bar's position, so a page can follow it while it plays (a chart marker, a date label). Value while the bar is open: { layer, attr, min, max, cursor, playing, mode }. min and max are the time window the map draws, as ISO text, live while playing or while a handle is dragged (written at most 10 times a second, the last position always); cursor is Point mode's cursor (ISO) or null; playing is true while the bar plays; mode is the bar's mode (auto, window, point, cumulative). Null when the bar is closed. Read-only: to move the window, write the time filter's bound parameters. Session state: not saved with the canvas.",
      "type": "string"
    },
    "selectKey": {
      "description": "Feature property published as each selected feature's id in selectParam. Defaults to the cell column on hex layers, else `id`.",
      "type": "string"
    },
    "stateParam": {
      "description": "Canvas parameter that mirrors the map's runtime state (camera, layer type, style, filters, SQL overrides) so other widgets can read it. It is saved with the canvas and restored on reload (the camera only when the config sets no centerLng/centerLat). On your own canvas layer edits are written into this config as you make them, so the parameter mostly carries the camera. The camera is `view`: { centerLng, centerLat, zoom, bearing, pitch, width, height }, written when a pan, zoom, rotate or tilt gesture ends (not during it). zoom is exact (6 decimals, Web Mercator with 512 px tiles), bearing and pitch are degrees, and width and height are the map canvas size in CSS pixels at that moment, so a page can project lng/lat to pixels; width and height are ignored when the camera is restored. A page can move the camera by writing `view` while the map is open: it jumps there, or flies there when the view carries `transition` (duration in ms, e.g. { centerLng, centerLat, zoom, transition: 1500 }). `transition` is used once: when the flight starts the map writes the view back without it, and a view restored on reload always jumps.",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string",
      "type": "string"
    }
  },
  "description": "Interactive map: a Mapbox basemap with every data layer (mvt, raster, geojson, h3, heatmap, arc, scatterplot, deck-geojson, fused-hex) rendered through deck.gl, plus `composite` level-of-detail layers made of several layers (any type), one per zoom range. Layers load data from a UDF directly (`udf`), from a tile endpoint (`tileUrl`) or from a Fused server's hex query endpoints (`fused-hex` with `source`). A DuckDB query (`sql`) reads UDF results on its own, or queries the rows of a `udf` or `fused-hex` layer (once over the tiles in view when the layer is tiled). A sidebar lets viewers restyle, filter and re-query layers at runtime.\n\n## Example \u2014 UDF result (GeoDataFrame)\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"buildings\",\n      \"type\": \"geojson\",\n      \"udf\": \"{{my_udf}}\",\n      \"tooltip\": true,\n      \"style\": { \"fillColor\": { \"type\": \"continuous\", \"attr\": \"height\", \"palette\": \"Sunset\" } }\n    }]\n  }\n}\n```\n\n## Example \u2014 UDF as H3 tiles\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"hexes\",\n      \"type\": \"h3\",\n      \"udf\": \"{{my_h3_udf}}\",\n      \"tile\": true,\n      \"style\": { \"fillColor\": { \"type\": \"continuous\", \"attr\": \"count\", \"domain\": [0, 500] } }\n    }]\n  }\n}\n```\n\n## Example \u2014 MVT tile layer\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"counties\",\n      \"type\": \"mvt\",\n      \"tileUrl\": \"https://tiles.fused.io/public/my_tileset/{z}/{x}/{y}\",\n      \"style\": { \"fillColor\": [100, 150, 200], \"opacity\": 0.6 }\n    }]\n  }\n}\n```\n\n## Example \u2014 rows from a canvas SQL source (h3-query, sql-runner)\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"calls\",\n      \"type\": \"h3\",\n      \"h3Column\": \"hex\",\n      \"data\": \"{{nyc311}}\",\n      \"sql\": \"SELECT hex, COUNT(*) AS calls FROM {{source}} GROUP BY 1\",\n      \"style\": { \"fillColor\": { \"type\": \"continuous\", \"attr\": \"calls\" } }\n    }]\n  }\n}\n```\n\n`data: \"{{name}}\"` draws the rows a canvas SQL source published (an h3-query or sql-runner widget's `name`, or another map's layer id) straight from DuckDB: no UDF runs, and the edge from that node to this one grants access, as for a UDF. Add `sql` to query them (`{{source}}` or `{{name}}` reads the rows). Row layers only (geojson, h3, scatterplot, heatmap, arc, or type omitted to detect), never tiles. A layer read as a source by its id (`{{layer_id}}`) gives the features it draws, one row each: the features' properties plus a `geometry` column holding each feature's geometry as GeoJSON text, read with `ST_GeomFromGeoJSON(geometry)` (null for a feature with none). This holds for rows a layer draws itself: inline GeoJSON, a tiled udf layer's loaded tiles (`tile: true`), and rows the map's own query drew. The column is decided for the whole layer: there is none when no feature has a geometry, and when any feature has a property named `geometry` that property is published as it is in every row and nothing is derived. H3 layers publish their properties alone (the cell column is the location). A layer that publishes something other than drawn rows has no derived column: a non-tiled udf layer publishes its result file as the UDF returned it (a GeoDataFrame's own geometry column is there as written), and a `data: \"{{name}}\"` layer is that source itself.\n\n## Example \u2014 SQL with lat/lng points and a filter\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"sites\",\n      \"type\": \"geojson\",\n      \"sql\": \"SELECT name, lat, lng, score FROM {{my_udf}}\",\n      \"filters\": [{ \"attr\": \"score\", \"type\": \"range\", \"min\": 0.5 }],\n      \"style\": { \"fillColor\": [255, 80, 0], \"pointRadius\": 8 }\n    }]\n  }\n}\n```\n\n## Example \u2014 raster tile layer\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"layers\": [{\n      \"id\": \"seismic\",\n      \"type\": \"raster\",\n      \"tileUrl\": \"https://udf.ai/<token>/run/tiles/{z}/{x}/{y}?format=png\",\n      \"style\": { \"opacity\": 0.8 }\n    }]\n  }\n}\n```\n\n## Example \u2014 indexed H3 data (fused-hex)\n\n```json\n{\n  \"type\": \"fused-map\",\n  \"props\": {\n    \"centerLng\": -73.985, \"centerLat\": 40.755, \"zoom\": 14,\n    \"layers\": [{\n      \"id\": \"nyc311-hex\",\n      \"type\": \"fused-hex\",\n      \"h3Column\": \"hex\",\n      \"minZoom\": 14,\n      \"source\": {\n        \"path\": \"s3://fused-asset/data/nyc311/\",\n        \"timeColumn\": \"created_date\",\n        \"dateMin\": \"2024-07-01\",\n        \"dateMax\": \"2024-07-07T23:59:59\",\n        \"variables\": [\"complaint_type\"]\n      },\n      \"tooltip\": [\"hex\", \"created_date\", \"complaint_type\"],\n      \"style\": { \"fillColor\": { \"type\": \"categorical\", \"attr\": \"complaint_type\", \"palette\": \"Bold\" } }\n    }]\n  }\n}\n```\n\n## Example \u2014 level of detail (composite)\n\nOne layer made of several layers (`levels`), each bound to a map zoom range: coarse aggregates zoomed out, fine cells or shapes zoomed in. Exactly one level draws at a time, the one whose `[minZoom, maxZoom)` holds the map zoom (on an overlap the highest minZoom wins; a zoom no level covers draws nothing). Crossing into another level keeps the previous one drawing until the new one has loaded the view (a tiled level: its tiles in view; a row level: its rows), then they swap in one frame, so the map never flashes empty; use this rather than several zoom-gated layers. **A level is a layer**: any type but composite (`fused-hex`, `fused-bbox`, `geojson`, `scatterplot`, `h3`, `heatmap`, `arc`, `mvt`, `raster`, `deck-geojson`), fed by that type's own keys (`source`, `udf` with `tile`, `data`, `sql`, `tileUrl`, ...), read and drawn exactly as that layer alone. A level without a `type` is `fused-hex` when it (or the composite) names a `source` path or endpoint, else detected from its data. The composite holds the defaults and a level stores only what differs, for every layer key: objects (`style`, `source`, `legend`) merge key by key over the composite's, a `fillColor` or `lineColor` replaces the composite's whole, arrays (`filters`, `tooltip`) and plain values (`sql`, `udf`, `type`, ...) replace, and `null` unsets the composite's value at that level (`\"sql\": null`: no query there). The composite's own `source` holds options every source level shares; `path` and `endpoint` are always the level's. `visible`, `visibleMinZoom` and `visibleMaxZoom` are the composite's only. Give each level an `id` (letters, digits, `_`, `-`; unique in the composite) so editing the list keeps the level on screen. A composite is two canvas SQL sources, `{{id}}` and `{{id_drawn}}`, following the level on screen: for a fused-hex level the raw rows of its tiles in view and the rows it draws; for a row level its rows and its filtered rows; empty for mvt and raster levels. A widget in the same node JSON reads them without an edge.\n\n```json\n{\n  \"id\": \"places\", \"name\": \"Places\", \"type\": \"composite\", \"h3Column\": \"hex\",\n  \"tooltip\": true,\n  \"style\": { \"fillColor\": { \"type\": \"continuous\", \"attr\": \"n\", \"palette\": \"Sunset\", \"scaleType\": \"quantile\" } },\n  \"levels\": [\n    { \"id\": \"z0\", \"maxZoom\": 8, \"source\": { \"path\": \"s3://bucket/places/hex5/\" } },\n    { \"id\": \"z8\", \"minZoom\": 8, \"maxZoom\": 13, \"type\": \"scatterplot\", \"data\": \"{{place_points}}\",\n      \"sql\": \"SELECT * FROM {{place_points}} WHERE n > 10\", \"style\": { \"pointRadius\": 3 } },\n    { \"id\": \"z13\", \"minZoom\": 13, \"type\": \"geojson\", \"udf\": \"{{place_shapes}}\", \"tile\": true }\n  ]\n}\n```\n\nRaster layers with a `tileUrl` fetch PNG tiles from a publicly reachable XYZ endpoint; only `opacity` and `visible` apply. `udf` with `tile: true` instead runs the UDF per tile through the workbench (or the canvas share token on a shared page), so no share token is needed and edits to the UDF re-render the layer.\n\n## Choosing a source\n\n- `udf` without `tile`: one whole run. Rows become features (geojson, h3, heatmap, arc, scatterplot); an image result becomes one `raster` picture at the bounds the run returned or was sent. Not valid for `mvt` \u2014 that needs `tile: true` with `udf`, or a `tileUrl`.\n- `udf` with `tile: true`: the UDF runs per XYZ tile; use for large or tile-shaped UDFs (`raster` \u2192 PNG, `h3` \u2192 hexagons, `geojson` \u2192 vector features). Tile layers never auto-fit.\n- `sql`: a DuckDB query over `{{udf}}` results; rows become features via geometryColumn / latColumn+lngColumn / h3Column. On a tiled layer (`udf` with `tile: true`, or `fused-hex`) it runs once over the rows of every tile loaded in the current view, reading them as `{{source}}`, which takes no `?params` (a udf layer may also write its own `{{udf}}`, bare or with exactly its own `?params`), and runs again as the view moves (pan, zoom), the query changes or a `$param` changes; no tile is refetched. WHERE, computed columns, GROUP BY, aggregates, LIMIT, ORDER BY and USING SAMPLE apply to the whole view; only a single SELECT (a WITH is fine) over `{{source}}` runs (no UNION, several statements, other UDFs or joins), and its result must keep the cell column (h3, `fused-hex`; a composite level drawn as `scatterplot` or `geojson` may return lat/lng or a geometry column instead) or the geometry columns (vector layers). `raster`, `mvt` and `tileUrl` layers take no `sql`.\n- `imagery` (`imagery` layers only): a data catalog imagery collection by name, e.g. `{\"collection\": \"hls2-s30\"}`, read for the map view as it settles (no UDF, no edge needed); settings left unset take the collection's defaults.\n- `source` (`fused-hex` only): a shared catalog hex dataset (`source.dataset`, e.g. `era5_daily`) or an indexed location (`source.path`, `/h3/query`), queried per XYZ tile; no `udf` (a `sql` runs once over the tiles in view as `{{source}}`).\n- Whole-run results larger than the viewer's \"Max amount of data to auto-load\" setting (default 50 MB) are not loaded until the viewer confirms, and UDFs marked for manual runs show a Run button instead of running on load. Prefer `tile: true`, a narrowing `sql`, or both for big datasets.\n\n## Layer types\n\n- `geojson`: polygons, lines and points from any source. `deck-geojson` is an alias of `geojson` and renders identically \u2014 prefer `geojson`.\n- `h3`: hexagons from `h3Column` (auto-detected from common names like hex, h3 when omitted), styled with `coverage`, `extruded`, `elevationAttr`; `coverageAttr` sizes each cell by a numeric column (mapped from `coverageDomain` onto `coverageRange`, times `coverage`; fused-hex too).\n- `scatterplot`: point circles; `pointRadius` in pixels (default 5), `lineColor`/`lineWidth` for the outline.\n- `heatmap`: density of points; weight comes from a continuous `fillColor.attr` (1 per point when fillColor is static), `pointRadius` is the kernel radius in pixels (default 30). Not pickable, no tooltip.\n- `arc`: one arc per row. Give the endpoints with `startLatColumn`/`startLngColumn` and `endLatColumn`/`endLngColumn` (auto-detected from common names when omitted), or a `source`/`target` property holding [lng, lat], or a LineString whose first and second vertices are the ends. `fillColor` colours the source end, `lineColor` the target end, `lineWidth` the arc width.\n- `mvt` / `raster`: tiled from `tileUrl`, or from `udf` with `tile: true`.\n- `imagery`: a data catalog imagery collection (satellite and aerial imagery, land cover, ...) read for the map view whenever it settles: `{\"id\": \"s2\", \"type\": \"imagery\", \"imagery\": {\"collection\": \"hls2-s30\", \"visualize\": \"True colour\", \"time\": \"2026-06-01/2026-06-30\", \"composite\": \"month\"}}`. Draws one image per scene (or H3 cells with `\"output\": \"h3\"`); a view too large for the collection's resolution shows a message until zoomed in. Never detected; not a composite level; no sql, filters, columns or tooltip; only `opacity` and `visible` style it.\n- `fused-hex`: H3 tiles queried from a Fused server; each XYZ tile's bbox is sent to `source.endpoint` (a full URL, or a path on the current server; `/catalog/hex/{name}/query` when `source.dataset` is set, `/h3/query` when only `source.path` is set). Both need the layer's `h3Column` set to the dataset's indexed space column (set `source.timeColumn` too so latest/first can order rows). Each hex's rows over the window are reduced to one (`reduce`: latest, first, mean, min, max, sum). Tiles load from zoom 7 unless `minZoom` is set, and nothing draws below it. A tile the server still rejects as too large shows an error: zoom in or narrow the window. Row cells cover their hexagon whole unless `style.coverage` is set (default 1, where other hex layers default to 0.9). It reads `source` instead of `udf`; `sql` runs once over every tile in view as `{{source}}`, before `reduce`. It is never auto-detected, never auto-fits and takes no `bounds`. Set `source.overview` (`{}` is enough) to outline, from zoom 3 up to the floor, the H3 cells of the files the query reads (no rows are read): one request lists them, with no tiles and no values, so the outlines show where data exists, not what it holds. For the world extent the whole dataset is listed. `overview.minZoom` (default 3) must sit below the floor for the overview to draw, and `overview.extent` limits the area it looks up and also confines the row tiles: none are requested outside it, and cells are drawn only inside it, overview and rows alike, by cell centre (default: the whole world). Overview cells are styled apart from the rows by `style.overview` (fused-hex only): `lineColor` and `fillColor` (default: light fill by row count, no stroke; a stroke is #afafaf once `lineWidth` is set) each take a single colour, `\"inherit\"` (the layer's own stroke/fill; when that is data-driven, no overview is drawn and a warning shows on the layer card, rows unaffected), or a data-driven `{type: \"continuous\"|\"categorical\", attr, ...}` colouring cells by `row_count_total` (rows in the whole file) or `row_count_window` (rows in the file sections the current date window reads) -- the only two overview attributes, since a files overview carries no other values. Also `lineWidth` (default 0 = no stroke), `opacity` (the fill's, default 0.35) and `coverage` (default 1).\n\n## Colours\n\n`style.fillColor` and `style.lineColor` accept an [r, g, b] or [r, g, b, a] array, a CSS colour string, or a data-driven object:\n\n- Continuous: `{ \"type\": \"continuous\", \"attr\": \"<numeric property>\", \"domain\": [min, max], \"palette\": \"Sunset\", \"steps\": 7, \"reverse\": false, \"nullColor\": \"#b8b8b8\", \"scaleType\": \"quantize\" }`. `domain` defaults to the data's min/max, `palette` to \"SunsetR\" (Sunset reversed). `scaleType` \"quantize\" (default) draws `steps` equal-width bands over the domain; \"quantile\" draws `steps` bands of roughly equal row count, with breaks from the data (`domain` is ignored). Continuous palettes: SunsetR, Global Warming, UberPool, Uber Viz Diverging, PiYG, Pink Wine, Sunrise, Ice And Fire, Magma, Sunset, SunsetDark, Teal, TealGrn, Emrld, BluGrn, BluYl, Mint, DarkMint, Purp, PurpOr, Magenta, Burg, BurgYl, RedOr, OrYel, Peach, PinkYl, BrwnYl, Uber Viz Sequential, Ocean Green, Purple Blue Yellow, Violet Ocean, Summer Sky, BuGn, BuPu, GnBu, OrRd, PuBu, PuBuGn, PuRd, RdPu, YlGn, YlGnBu, YlOrBr, YlOrRd, Blues, Greens, Greys, Oranges, Purples, Reds, BrBG, PRGn, PuOr, RdBu, RdGy, RdYlBu, RdYlGn, Spectral, Turbo, Viridis, Inferno, Plasma, Cividis, Warm, Cool, CubehelixDefault, Sinebow, Rainbow. Of these, Uber Viz Diverging, UberPool, Ice And Fire, BrBG, PiYG, PRGn, PuOr, RdBu, RdGy, RdYlBu, RdYlGn, Spectral are diverging.\n- Categorical: `{ \"type\": \"categorical\", \"attr\": \"<property>\", \"colors\": { \"<value>\": \"#hex\" }, \"palette\": \"Bold\", \"nullColor\": \"rgba(128,128,128,0.5)\" }`. Omit `colors` to auto-assign from the palette (default \"Bold\"). Categorical palettes: Bold, Vivid, Safe, Prism, Uber Viz Qualitative, Tol Bright, Tol Vibrant, Tol Muted, Tol Medium Contrast, Tol Light, Okabe Ito, Accent, Dark2, Paired, Pastel1, Pastel2, Set1, Set2, Set3, Tableau10. Any other palette name is invalid.\n\n- Per row: `{ \"type\": \"rgb\", \"attr\": \"<column>\" }` paints each row in the colour its own `attr` holds: an [r, g, b] or [r, g, b, a] list (0-255), CSS text (`#rrggbb`, `#rrggbbaa`, `rgb(...)`, `rgba(...)`) or an integer 0xRRGGBB. Or name one column per channel: `{ \"type\": \"rgb\", \"r\": \"<column>\", \"g\": \"<column>\", \"b\": \"<column>\", \"a\": \"<column> | 0-255\" }` (a defaults to 255). Compute the colour as a function of any columns in the layer's `sql`, e.g. `SELECT *, [least(255, ndvi * 255)::INT, 120, 40] AS color FROM {{source}}` with `\"attr\": \"color\"`, or draw a raster's own pixel colours with `\"r\": \"r\", \"g\": \"g\", \"b\": \"b\"`. A row with no valid colour draws `nullColor` (default \"rgba(128,128,128,0.5)\"). Alpha multiplies with the layer's `opacity`. Works for `fillColor` and `lineColor` on h3, fused-hex, geojson, scatterplot and arc layers; no legend is drawn for it, and a fused-hex overview falls back to its default colours.\n\nA legend is drawn only for data-driven colours (see `legend` and `showLegend`).\n\n`layerBlending` (`normal`, `additive`, `subtractive`) sets how all data layers blend where they overlap, as kepler.gl's Layer blending does; omit it for normal.\n\n## Labels\n\n`style.labels` writes a column's value as text next to every point, always shown (kepler.gl's point layer Labels): `\"labels\": [{ \"field\": \"name\" }, { \"field\": \"score\", \"position\": \"bottom\", \"size\": 14, \"color\": [255, 220, 120] }]`. Each entry needs only `field`; the rest default to kepler.gl's, but the colours follow the basemap when unset: `color` (array or CSS text) white on a dark basemap and near-black [20,20,20] on a light one, `outlineColor` and `backgroundColor` the contrasting one; `size` 18 (1-100, drawn at two thirds in pixels), `weight` 400 (100-900), `outlineWidth` 0 (0-1), `background` false, `position` \"right\" (one of top-left, top, top-right, left, center, right, bottom-left, bottom, bottom-right; off-centre text keeps clear of the point), `rotationField` (a numeric column of degrees). Labels sharing a position stack. `style.hideOverlappingLabels: true` hides a point's labels where they would overlap another point's labels on the layer (a point's labels show or hide together). Point and MultiPoint features of scatterplot, geojson, deck-geojson, mvt and fused-bbox layers only (whole results and tiles); a point without a value gets no text, and a label hides and fades with its point and layer.\n\n## Filters\n\nA layer's `filters` keep the features that pass every one: `{ \"attr\": \"score\", \"type\": \"range\", \"min\": 0.5 }`, `{ \"attr\": \"kind\", \"type\": \"categories\", \"values\": [\"a\", \"b\"] }`, or a time window `{ \"attr\": \"datetime\", \"type\": \"time\", \"min\": \"2025-01-06\", \"max\": \"2025-01-13T12:00:00Z\" }`. A time filter reads ISO dates and datetimes (no zone means UTC), common date text and epoch numbers; its bounds are ISO text, epoch milliseconds, or a `$param`. The sidebar types time columns as times and a time filter has a Time playback button: it opens a bar along the bottom of the map that plays the window across the data, as kepler.gl's time filter does (any layer with rows, tiled layers over their loaded tiles; not rasters). The bar's settings are kept on the filter as `playbackOptions` (mode auto | window | point | cumulative, skipEmpty, interval such as \"1-day\", timezone, timeFormat, yAxis { field, aggregation, fit }, collapsed, speed such as 2), every key optional. A fused-hex layer plays any time column. On its time column (source.timeColumn), when that is a series of daily or hourly steps, it plays one time step at a time: the window is one step, play moves 4 steps a second at 1\u00d7 and skips steps with no rows, and `source.reduce` is ignored while the filter holds one step. A paused or closed bar leaves that step in the filter (min and max equal), and the layer keeps drawing it; Reset clears it and the layer reduces again.",
  "$defs": {
    "fusedMapPalette": {
      "enum": [
        "Sunset",
        "SunsetR",
        "SunsetDark",
        "Teal",
        "TealGrn",
        "Emrld",
        "BluGrn",
        "BluYl",
        "Mint",
        "DarkMint",
        "Purp",
        "PurpOr",
        "Magenta",
        "Burg",
        "BurgYl",
        "RedOr",
        "OrYel",
        "Peach",
        "PinkYl",
        "BrwnYl",
        "Bold",
        "Vivid",
        "Safe",
        "Prism",
        "Uber Viz Sequential",
        "Global Warming",
        "Sunrise",
        "Ocean Green",
        "Pink Wine",
        "Purple Blue Yellow",
        "Violet Ocean",
        "Summer Sky",
        "Uber Viz Diverging",
        "UberPool",
        "Ice And Fire",
        "Uber Viz Qualitative",
        "Tol Bright",
        "Tol Vibrant",
        "Tol Muted",
        "Tol Medium Contrast",
        "Tol Light",
        "Okabe Ito",
        "BuGn",
        "BuPu",
        "GnBu",
        "OrRd",
        "PuBu",
        "PuBuGn",
        "PuRd",
        "RdPu",
        "YlGn",
        "YlGnBu",
        "YlOrBr",
        "YlOrRd",
        "Blues",
        "Greens",
        "Greys",
        "Oranges",
        "Purples",
        "Reds",
        "BrBG",
        "PiYG",
        "PRGn",
        "PuOr",
        "RdBu",
        "RdGy",
        "RdYlBu",
        "RdYlGn",
        "Spectral",
        "Accent",
        "Dark2",
        "Paired",
        "Pastel1",
        "Pastel2",
        "Set1",
        "Set2",
        "Set3",
        "Turbo",
        "Viridis",
        "Inferno",
        "Magma",
        "Plasma",
        "Cividis",
        "Warm",
        "Cool",
        "CubehelixDefault",
        "Sinebow",
        "Rainbow",
        "Tableau10"
      ]
    }
  }
}
~~~

## gallery-input

Image-card gallery input with horizontal, vertical, or grid layout and SQL or static options.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the gallery",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular gallery input.",
      "type": "string"
    },
    "sql": {
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return value, title, and image columns. Takes precedence over options. Requires at least one {{udf_name}} placeholder.",
      "type": "string"
    },
    "options": {
      "description": "Static array of options. Used when sql is not provided or when sql fails. Each option must have value, title, and image.",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "value": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "object",
                "propertyNames": {
                  "type": "string"
                },
                "additionalProperties": {}
              }
            ]
          },
          "title": {
            "type": "string",
            "description": "Title displayed under the image"
          },
          "image": {
            "type": "string",
            "description": "Image URL or base64 data URL"
          }
        },
        "required": [
          "value",
          "title",
          "image"
        ],
        "description": "A single gallery option with value, title, and image. String options with empty value are filtered out."
      }
    },
    "defaultValue": {
      "default": "",
      "description": "Initial value when no canvas/form value exists. Can be a constant string, UDF query (e.g., {{my_udf.default_id[0]}}), or a JSON object matching an option value.",
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        }
      ]
    },
    "mode": {
      "default": "horizontal",
      "description": "Layout mode. Use horizontal for a horizontal scroll row, vertical for a vertical scroll column, or grid for a non-scrollable wrapping layout. Legacy values carousel and vertical-carousel are still supported.",
      "type": "string",
      "enum": [
        "horizontal",
        "vertical",
        "grid",
        "carousel",
        "vertical-carousel"
      ]
    },
    "nullable": {
      "default": false,
      "description": "If true, the gallery does not auto-select the first option when no defaultValue is provided. The param starts cleared/null.",
      "type": "boolean"
    },
    "cardHeight": {
      "default": 200,
      "description": "Card height in pixels.",
      "type": "number",
      "exclusiveMinimum": 0
    },
    "cardWidth": {
      "default": 280,
      "description": "Card width in pixels.",
      "type": "number",
      "exclusiveMinimum": 0
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 8px; max-width: 640px\")",
      "type": "string"
    }
  },
  "description": "An image-card gallery input with horizontal, vertical, or grid layout that syncs with canvas parameters. Prefer sql (DuckDB query with {{udf_name}} placeholders returning value, title, and image columns) for dynamic options from UDF DataFrames. Fall back to options array for static choices.\n\n## Example \u2014 SQL\n\n```json\n{\n  \"type\": \"gallery-input\",\n  \"props\": {\n    \"label\": \"Select a dataset\",\n    \"param\": \"dataset\",\n    \"sql\": \"SELECT id AS value, name AS title, thumbnail AS image FROM {{datasets}}\"\n  }\n}\n```\n\n## Example \u2014 static options\n\n```json\n{\n  \"type\": \"gallery-input\",\n  \"props\": {\n    \"label\": \"Select style\",\n    \"param\": \"map_style\",\n    \"options\": [\n      { \"value\": \"dark\", \"title\": \"Dark\", \"image\": \"https://example.com/dark.png\" },\n      { \"value\": \"light\", \"title\": \"Light\", \"image\": \"https://example.com/light.png\" }\n    ]\n  }\n}\n```"
}
~~~

## h3-query

Named SQL source from an H3 dataset query.

~~~json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "pattern": "^[a-zA-Z_][a-zA-Z0-9_]*$",
      "description": "Logical source name exposed to SQL widgets via {{name}}."
    },
    "endpoint": {
      "description": "Query endpoint speaking the /h3/query parameters: a full URL or a path relative to the current server root, such as /catalog/hex/{name}/query for a catalog dataset. Defaults to /h3/query. The viewer's token is sent only to the client's own server. Accepts a $param reference.",
      "type": "string"
    },
    "path": {
      "description": "Indexed H3 dataset location (as listed by GET /h3/datasets). Required for /h3/query; a catalog dataset's endpoint names its dataset, so path is not sent there. Accepts a $param reference.",
      "type": "string"
    },
    "cell": {
      "description": "Spatial selector: an H3 cell id as a hex string; rows filed under it or its descendants.",
      "type": "string"
    },
    "lat": {
      "description": "Spatial selector: point latitude (with lng).",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "lng": {
      "description": "Spatial selector: point longitude (with lat).",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "minLng": {
      "description": "Spatial selector: bounding box west edge.",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "minLat": {
      "description": "Spatial selector: bounding box south edge.",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "maxLng": {
      "description": "Spatial selector: bounding box east edge.",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "maxLat": {
      "description": "Spatial selector: bounding box north edge.",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "hexMin": {
      "description": "Spatial selector: raw H3 cell-id range start (hex string).",
      "type": "string"
    },
    "hexMax": {
      "description": "Spatial selector: raw H3 cell-id range end (hex string).",
      "type": "string"
    },
    "timeMin": {
      "description": "Inclusive ISO datetime; start of the time window.",
      "type": "string"
    },
    "timeMax": {
      "description": "Inclusive ISO datetime; end of the time window.",
      "type": "string"
    },
    "dateMin": {
      "description": "Alias of timeMin, as fused-hex sources name it.",
      "type": "string"
    },
    "dateMax": {
      "description": "Alias of timeMax, as fused-hex sources name it.",
      "type": "string"
    },
    "columns": {
      "description": "Columns to return; omitted means every column. An array, a comma-separated string, or a $param reference.",
      "anyOf": [
        {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        {
          "type": "string"
        }
      ]
    },
    "variables": {
      "description": "Alias of columns, as fused-hex sources name it.",
      "anyOf": [
        {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        {
          "type": "string"
        }
      ]
    },
    "partition": {
      "description": "Partition filter, keyed by partition column: {\"scenario\": [\"ssp245\", \"ssp585\"], \"date\": \"2050-01\"}.",
      "anyOf": [
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        },
        {
          "type": "string"
        }
      ]
    },
    "partitionRange": {
      "description": "Partition range filter, keyed by partition column: {\"date\": [\"2050-01\", \"2050-06\"]}; null for an open end.",
      "anyOf": [
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        },
        {
          "type": "string"
        }
      ]
    },
    "maxRowGroups": {
      "description": "Most row groups the server reads per page (server default 1024, max 4096).",
      "anyOf": [
        {
          "type": "number"
        },
        {
          "type": "string"
        }
      ]
    },
    "maxPages": {
      "default": 16,
      "description": "Most pages the widget follows before giving up. Defaults to 16; every page is held in browser memory.",
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    },
    "loader": {
      "description": "How the rows are read. auto (the default) reads them in the browser where the viewer can (the client's own server, a signed-in viewer and an execution environment), and otherwise, or when the browser fails before the first page (the plan is refused, the loader cannot start, storage fails, the plan needs more than maxChunks), through the regional reader service when the client is configured with one, then the server. server has the server read the row groups and answer Parquet pages. browser reads the row groups from object storage in the browser, from a plan (format=browser) trimmed to the query there; it does not fall back on failure. The plan comes from the regional reader where the client is configured with one, else from the server. It needs the client's own server, a signed-in viewer and an execution environment (a catalog dataset needs the reader and no execution environment) and fails without them, except under a canvas share token, where it reads through the server instead. reader sends the query to the regional reader service (fast path for read-only Parquet pages) when the client is configured with one, and falls back to server when it is not configured or refuses the request. A catalog dataset endpoint (/catalog/hex/{name}/query) can be read in the browser only when the client is configured with a regional reader, which plans it; without one, auto and browser both read it through the regional reader, then the server.",
      "type": "string",
      "enum": [
        "server",
        "browser",
        "auto",
        "reader"
      ]
    },
    "maxChunks": {
      "description": "Browser and auto loaders only: most chunks (storage range requests) the browser may fetch for one page of the result. Defaults to 1000. With auto, a query whose plan is over the limit before its first page is read through the regional reader or the server instead; with browser, it is not loaded and the source reports an error naming the value to set here.",
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    }
  },
  "required": [
    "name"
  ],
  "description": "Runs one GET /h3/query against an indexed H3 dataset, lands the Parquet result in DuckDB and exposes it as a named SQL source. Any SQL widget in reach of this node (the same node, or one connected by an edge) references the result via {{name}}; children are rendered as given. Every string or number prop accepts a $param reference (\"$lat\") or inline text (\"$year-01-01\"); the query waits until every referenced parameter has a value and re-runs when one changes. At most one spatial selector: cell, lat+lng, the four bounding box edges, or hexMin+hexMax; none reads the whole dataset.\n\n## Example\n\n```json\n{\n  \"type\": \"h3-query\",\n  \"props\": {\n    \"name\": \"nyc311\",\n    \"path\": \"s3://fused-asset/data/nyc311/\",\n    \"minLng\": -73.99, \"minLat\": 40.75, \"maxLng\": -73.98, \"maxLat\": 40.76,\n    \"timeMin\": \"$date_min\", \"timeMax\": \"$date_max\",\n    \"columns\": [\"hex\", \"created_date\", \"complaint_type\"]\n  },\n  \"children\": [\n    { \"type\": \"sql-table\", \"props\": { \"sql\": \"SELECT complaint_type, COUNT(*) AS calls FROM {{nyc311}} GROUP BY 1 ORDER BY 2 DESC LIMIT 10\" } }\n  ]\n}\n```"
}
~~~

## heatmap-chart

Heatmap chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'x', 'y', and 'value' columns."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "showValues": {
      "default": false,
      "description": "Show numeric values inside each cell.",
      "type": "boolean"
    },
    "cellGap": {
      "default": 4,
      "description": "Gap between heatmap cells in pixels.",
      "type": "number"
    },
    "minCellHeight": {
      "default": 28,
      "description": "Minimum cell height in pixels.",
      "type": "number"
    },
    "lowColor": {
      "default": "#111827",
      "description": "Color for the minimum value.",
      "type": "string"
    },
    "highColor": {
      "default": "#E8FF59",
      "description": "Color for the maximum value.",
      "type": "string"
    },
    "xLabel": {
      "description": "Optional x-axis title.",
      "type": "string"
    },
    "yLabel": {
      "description": "Optional y-axis title.",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string.",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A matrix heatmap powered by DuckDB SQL. Query must return x, y, and value columns.\n\n## Example\n\n```json\n{\n  \"type\": \"heatmap-chart\",\n  \"props\": {\n    \"sql\": \"SELECT day_of_week AS x, hour AS y, COUNT(*) AS value FROM {{events}} GROUP BY 1, 2\",\n    \"title\": \"Events by Day and Hour\"\n  }\n}\n```"
}
~~~

## html

Sandboxed HTML renderer with $param and {{udf}} substitution and window.fused API.

~~~json
{
  "type": "object",
  "properties": {
    "value": {
      "default": "",
      "description": "Raw HTML value. Supports $param_name placeholders for dynamic values and {{udf_name}} to inline HTML template or stringified UDF output.",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles for the container (e.g., \"min-height: 200px\")",
      "type": "string"
    },
    "keepUnsetParams": {
      "description": "Leave $name as written when the parameter is not set (as HTML template nodes do) instead of replacing it with an empty string, so JavaScript names that start with $ keep working.",
      "type": "boolean"
    }
  },
  "description": "Sandboxed HTML with $param_name and {{udf_name}} substitution. Exposes window.fused: fused.env (\"workbench\"); fused.params.get(name) / .getAll() / .set(name, value) / .set({...}) / .set(name, null) to clear / .onChange(cb), backed by canvas params so connected nodes and $param placeholders react; await fused.runPython(udfName, params) to run a connected canvas UDF and get its JSON result; and await fused.query(sql, { params, maxRows }) to run one DuckDB SELECT over {{name}} sources (a connected fused-map's layer id, a sql-runner's or h3-query's name, or a connected UDF) and get the rows.\n\n## Example\n\n```json\n{\n  \"type\": \"html\",\n  \"props\": {\n    \"value\": \"<h2>Hello, $user_name!</h2><p>Selected city: <b>$city</b></p>\"\n  }\n}\n```"
}
~~~

## iframe

Embed a web page or HTML-returning UDF in an iframe using http(s) URLs, $param URL templates, or {{udf}} placeholders.

~~~json
{
  "type": "object",
  "properties": {
    "src": {
      "type": "string",
      "description": "Absolute http or https URL, optionally with $param references, or an exact UDF placeholder like {{udf}} or {{udf?name=$param}}."
    },
    "title": {
      "description": "Accessible title for the embedded content",
      "type": "string"
    },
    "allow": {
      "description": "Optional allow attribute (e.g. camera; microphone; geolocation)",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"border-radius: 8px\")",
      "type": "string"
    }
  },
  "required": [
    "src"
  ],
  "description": "Embeds a web page or HTML-returning UDF in an iframe. Use for dashboards, docs, or any site that permits framing.\n\n## Example\n\n```json\n{\n  \"type\": \"iframe\",\n  \"props\": {\n    \"src\": \"https://docs.fused.io\",\n    \"title\": \"Fused documentation\",\n    \"style\": \"border-radius: 8px; height: 500px\"\n  }\n}\n```"
}
~~~

## image

Display an image from a URL, base64 data URL, or signable storage path.

~~~json
{
  "type": "object",
  "properties": {
    "src": {
      "type": "string",
      "description": "Image URL, base64 data URL, or signable storage path (e.g., \"s3://bucket/image.png\")"
    },
    "alt": {
      "description": "Accessible description of the image",
      "type": "string"
    },
    "objectFit": {
      "default": "contain",
      "description": "How the image fits its container",
      "type": "string",
      "enum": [
        "contain",
        "cover",
        "fill",
        "none",
        "scale-down"
      ]
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"opacity: 0.8; border-radius: 8px\")",
      "type": "string"
    }
  },
  "required": [
    "src"
  ],
  "description": "Displays an image from a URL, base64 data URL, or signable storage path. Useful for showing pasted images, charts, or any visual asset.\n\n## Example\n\n```json\n{\n  \"type\": \"image\",\n  \"props\": {\n    \"src\": \"https://example.com/map.png\",\n    \"alt\": \"Map preview\",\n    \"objectFit\": \"contain\"\n  }\n}\n```"
}
~~~

## kepler-map

Embed the Kepler.gl viewer for a workspace UDF. Use {{udf_1}} to bind the connected UDF via a slot, or supply a plain UDF name as a fallback.

~~~json
{
  "type": "object",
  "properties": {
    "udf": {
      "type": "string",
      "minLength": 1,
      "description": "UDF slot placeholder (e.g. {{udf_1}}) or plain UDF name whose results should be displayed in Kepler.gl."
    },
    "title": {
      "description": "Accessible title for the embedded Kepler.gl map",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"min-height: 480px; border-radius: 8px\")",
      "type": "string"
    }
  },
  "required": [
    "udf"
  ],
  "description": "Embeds the Kepler.gl viewer for a UDF in the workspace. Accepts a {{udf_N}} slot placeholder or a plain UDF name. Uses a parquet share URL when the canvas is shared; falls back to a temporary GeoJSON upload otherwise.\n\n## Example\n\n```json\n{\n  \"type\": \"kepler-map\",\n  \"props\": {\n    \"udf\": \"{{my_udf}}\",\n    \"title\": \"My Kepler Map\",\n    \"style\": \"min-height: 480px; border-radius: 8px;\"\n  }\n}\n```"
}
~~~

## line-chart

Line/area chart for time series driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'label' and 'value' columns. Optional 'series' column for multi-line charts."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "lineColor": {
      "default": "#E8FF59",
      "description": "Line color for single-series charts. Ignored when multiple series are present (auto-palette is used). Default is Fused lime yellow (#E8FF59).",
      "type": "string"
    },
    "lineWidth": {
      "default": 2,
      "description": "Line stroke width in pixels.",
      "type": "number"
    },
    "lineOpacity": {
      "default": 1,
      "description": "Line stroke opacity from 0 (transparent) to 1 (solid).",
      "type": "number"
    },
    "showDots": {
      "default": false,
      "description": "Show data point dots on the line.",
      "type": "boolean"
    },
    "dotSize": {
      "default": 3,
      "description": "Radius of data point dots in pixels.",
      "type": "number"
    },
    "activeDotSize": {
      "default": 5,
      "description": "Radius of the active (hovered) data point dot in pixels.",
      "type": "number"
    },
    "showArea": {
      "default": true,
      "description": "Fill the area under the line with a gradient.",
      "type": "boolean"
    },
    "areaOpacity": {
      "default": 0.2,
      "description": "Opacity of the area fill (0-1). Only used when showArea is true.",
      "type": "number"
    },
    "curveType": {
      "default": "smooth",
      "description": "Interpolation curve: \"linear\" for straight segments, \"smooth\" for bezier curves, \"step\" for stepped lines.",
      "type": "string",
      "enum": [
        "linear",
        "smooth",
        "step"
      ]
    },
    "showGrid": {
      "default": true,
      "description": "Show subtle grid lines behind the chart.",
      "type": "boolean"
    },
    "showLegend": {
      "default": true,
      "description": "Show legend for multi-series charts. Auto-hidden when there is only one series.",
      "type": "boolean"
    },
    "rotateLabels": {
      "default": true,
      "description": "Rotate x-axis labels -45 degrees. Useful for long date strings.",
      "type": "boolean"
    },
    "xAxisFontSize": {
      "default": 11,
      "description": "Font size for x-axis labels in pixels.",
      "type": "number"
    },
    "yAxisFontSize": {
      "default": 11,
      "description": "Font size for y-axis labels in pixels.",
      "type": "number"
    },
    "bottomMargin": {
      "description": "Bottom margin in pixels. Overrides the auto-calculated value from rotateLabels. Useful when labels are clipped.",
      "type": "number"
    },
    "beginAtZero": {
      "default": true,
      "description": "Force the y-axis to start at 0. Ignored if yMin is set.",
      "type": "boolean"
    },
    "yMin": {
      "description": "Fixed minimum value for the y-axis. Overrides beginAtZero.",
      "type": "number"
    },
    "yMax": {
      "description": "Fixed maximum value for the y-axis.",
      "type": "number"
    },
    "animationMs": {
      "default": 300,
      "description": "Animation duration in milliseconds. 0 disables animation. Animation only plays on data changes, not on zoom/resize.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 8px; background-color: #1a1a1a\")",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A line/area chart for time series data, powered by DuckDB SQL queries. Query must return 'label' and 'value' columns. Add a 'series' column for multiple lines.\n\n## Example\n\n```json\n{\n  \"type\": \"line-chart\",\n  \"props\": {\n    \"sql\": \"SELECT date AS label, revenue AS value FROM {{sales}} ORDER BY 1\",\n    \"title\": \"Revenue Over Time\"\n  }\n}\n```\n\n## Example \u2014 multi-series\n\n```json\n{\n  \"type\": \"line-chart\",\n  \"props\": {\n    \"sql\": \"SELECT date AS label, count AS value, category AS series FROM {{events}} ORDER BY 1, 3\",\n    \"title\": \"Events by Category\",\n    \"showArea\": true,\n    \"curveType\": \"smooth\"\n  }\n}\n```"
}
~~~

## map

Legacy live UDF map kept for existing canvases. For new widgets prefer fused-map when it is listed in this catalog.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label above the map",
      "type": "string"
    },
    "param": {
      "description": "Canvas parameter for bounds [west, south, east, north]",
      "type": "string"
    },
    "sendParam": {
      "default": false,
      "description": "Whether to send the bounds to the canvas",
      "type": "boolean"
    },
    "centerLng": {
      "default": -74,
      "type": "number"
    },
    "centerLat": {
      "default": 40.7,
      "type": "number"
    },
    "zoom": {
      "default": 12,
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"border-radius: 8px; overflow: hidden\")",
      "type": "string"
    },
    "layers": {
      "type": "array",
      "items": {
        "anyOf": [
          {
            "type": "object",
            "properties": {
              "udf": {
                "type": "string",
                "description": "Name of the UDF"
              },
              "visible": {
                "description": "Whether the layer is visible",
                "type": "boolean"
              },
              "vizConfig": {
                "description": "Visualization configuration for the layer",
                "type": "object",
                "propertyNames": {
                  "type": "string"
                },
                "additionalProperties": {}
              },
              "tile": {
                "description": "Connect as tile mode. By default layers connect as viewport (fetches data for the current map view as a single request).",
                "type": "boolean"
              }
            },
            "required": [
              "udf"
            ]
          },
          {
            "type": "string",
            "description": "Name of the UDF"
          }
        ],
        "description": "Layer configuration or UDF name"
      }
    },
    "mapStyle": {
      "description": "Map style",
      "type": "string",
      "enum": [
        "light",
        "dark",
        "satellite",
        "blank"
      ]
    },
    "autoFit": {
      "default": true,
      "description": "Automatically fit the map viewport to the loaded data bounds. When true, the map zooms once to frame the union of all layers' data after they first load, then leaves the viewport under user control (it does not re-fit on later pans or re-runs). When false, the map opens at centerLng/centerLat/zoom.",
      "type": "boolean"
    }
  },
  "required": [
    "layers"
  ],
  "description": "DEPRECATED \u2014 use `fused-map` for new widgets (same UDF loading, plus a sidebar for styling, filters and SQL, and no share token needed). Kept only so existing canvases keep rendering.\n\nInteractive Mapbox map that renders live UDF layers. UDF names must use `{{double-brace}}` syntax. A UDF that returns a GeoDataFrame renders by default. A plain DataFrame renders only with a matching vizConfig \u2014 e.g. a DataFrame with an H3 `hex` column rendered via a `hexLayer` (H3HexagonLayer). A plain DataFrame with only lat/lon columns won't render here; use the `fused-map` widget's geojson layer for that.\n\n## Example \u2014 points\n\n```json\n{\n  \"type\": \"map\",\n  \"props\": {\n    \"centerLng\": -122.43,\n    \"centerLat\": 37.76,\n    \"zoom\": 11,\n    \"mapStyle\": \"dark\",\n    \"layers\": [\"{{my_udf}}\"]\n  }\n}\n```\n\n## Example \u2014 polygons\n\n```json\n{\n  \"type\": \"map\",\n  \"props\": {\n    \"centerLng\": -74,\n    \"centerLat\": 40.7,\n    \"zoom\": 10,\n    \"mapStyle\": \"dark\",\n    \"sendParam\": true,\n    \"autoFit\": true,\n    \"layers\": [\n      {\n        \"udf\": \"{{my_udf}}\"\n      }\n    ]\n  }\n}\n```\n\n## Example \u2014 tile layer\n\n```json\n{\n  \"type\": \"map\",\n  \"props\": {\n    \"layers\": [\n      {\n        \"udf\": \"{{my_udf}}\",\n        \"tile\": true,\n        \"vizConfig\": {\n          \"tileLayer\": {\n            \"@@type\": \"TileLayer\",\n            \"minZoom\": 0,\n            \"maxZoom\": 19,\n            \"tileSize\": 256\n          },\n          \"vectorLayer\": {\n            \"@@type\": \"GeoJsonLayer\",\n            \"stroked\": true,\n            \"filled\": false,\n            \"lineWidthMinPixels\": 1\n          }\n        }\n      }\n    ]\n  }\n}\n```\n\n## Example \u2014 H3 hexagons (plain DataFrame with a `hex` column)\n\n```json\n{\n  \"type\": \"map\",\n  \"props\": {\n    \"layers\": [\n      {\n        \"udf\": \"{{my_h3_udf}}\",\n        \"vizConfig\": {\n          \"hexLayer\": {\n            \"@@type\": \"H3HexagonLayer\",\n            \"stroked\": true,\n            \"filled\": true,\n            \"pickable\": true,\n            \"extruded\": false,\n            \"opacity\": 1,\n            \"coverage\": 0.9,\n            \"lineWidthMinPixels\": 5,\n            \"getHexagon\": \"@@=properties.hex\",\n            \"getFillColor\": [255, 165, 0, 180],\n            \"getLineColor\": [200, 200, 200, 255]\n          }\n        }\n      }\n    ]\n  }\n}\n```\n\n## Example \u2014 raster tile layer\n\n```json\n{\n  \"type\": \"map\",\n  \"props\": {\n    \"centerLng\": -122.43,\n    \"centerLat\": 37.76,\n    \"zoom\": 11,\n    \"mapStyle\": \"dark\",\n    \"layers\": [\n      {\n        \"udf\": \"{{my_raster_udf}}\",\n        \"tile\": true,\n        \"vizConfig\": {\n          \"tileLayer\": { \"@@type\": \"TileLayer\", \"minZoom\": 0, \"maxZoom\": 19, \"tileSize\": 256 },\n          \"rasterLayer\": { \"@@type\": \"BitmapLayer\", \"opacity\": 0.7 }\n        }\n      }\n    ]\n  }\n}\n```\n\nHere `my_raster_udf` returns a raster array (e.g. via `arr_to_plasma`)."
}
~~~

## map-bounds

Map that syncs viewport bounds to param.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label above the map",
      "type": "string"
    },
    "param": {
      "description": "Canvas parameter for bounds [west, south, east, north]",
      "type": "string"
    },
    "centerLng": {
      "default": -74,
      "type": "number"
    },
    "centerLat": {
      "default": 40.7,
      "type": "number"
    },
    "zoom": {
      "default": 12,
      "type": "number"
    },
    "styleUrl": {
      "default": "mapbox://styles/mapbox/dark-v10",
      "type": "string"
    },
    "buttonLabel": {
      "default": "Send View",
      "type": "string"
    },
    "autoSend": {
      "default": false,
      "type": "boolean"
    },
    "autoSendDebounceMs": {
      "default": 600,
      "type": "number"
    },
    "showSearch": {
      "default": false,
      "description": "Show a geocoder search bar overlay on the map.",
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"border-radius: 8px; overflow: hidden\")",
      "type": "string"
    }
  },
  "description": "Interactive Mapbox map that syncs viewport bounds [west, south, east, north] with a canvas parameter. Supports auto-send on pan/zoom or manual send via button.\n\n## Example\n\n```json\n{\n  \"type\": \"map-bounds\",\n  \"props\": {\n    \"param\": \"viewport\",\n    \"centerLng\": -74,\n    \"centerLat\": 40.7,\n    \"zoom\": 12,\n    \"autoSend\": true\n  }\n}\n```"
}
~~~

## map-h3

Map that emits H3 cell at center.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label above the map",
      "type": "string"
    },
    "param": {
      "description": "Canvas parameter for the H3 cell string",
      "type": "string"
    },
    "paramType": {
      "default": "string",
      "description": "Emit the H3 cell as a hex string (\"string\") or as a BigInt number (\"int\").",
      "type": "string",
      "enum": [
        "string",
        "int"
      ]
    },
    "centerLng": {
      "default": -74,
      "type": "number"
    },
    "centerLat": {
      "default": 40.7,
      "type": "number"
    },
    "zoom": {
      "default": 12,
      "type": "number"
    },
    "h3Res": {
      "description": "Fixed H3 resolution (0-15). If omitted, resolution is auto-derived from the map zoom level.",
      "type": "integer",
      "minimum": 0,
      "maximum": 15
    },
    "resOffset": {
      "default": 0,
      "description": "Offset added to the auto-derived resolution. Positive = smaller hexes, negative = bigger hexes.",
      "type": "integer",
      "minimum": -9007199254740991,
      "maximum": 9007199254740991
    },
    "hexColor": {
      "default": "#E8FF59",
      "description": "Hex outline & fill color.",
      "type": "string"
    },
    "hexOpacity": {
      "default": 0.03,
      "description": "Hex fill opacity. 0 = transparent, 1 = solid. Default 0.03 for a very slight fill.",
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "showDetails": {
      "default": true,
      "description": "Show hex ID and resolution overlay on the map.",
      "type": "boolean"
    },
    "styleUrl": {
      "default": "mapbox://styles/mapbox/dark-v11",
      "type": "string"
    },
    "showBasemapSwitcher": {
      "default": true,
      "description": "Show Dark / Light / Satellite basemap toggle on the map.",
      "type": "boolean"
    },
    "buttonLabel": {
      "default": "Send H3 cell",
      "type": "string"
    },
    "autoSend": {
      "default": false,
      "type": "boolean"
    },
    "autoSendDebounceMs": {
      "default": 300,
      "type": "number"
    },
    "sendOnMove": {
      "default": false,
      "description": "When true and autoSend is true, emit when the hex changes while dragging/zooming (debounce defaults to 0). When false, emit only when movement ends.",
      "type": "boolean"
    },
    "maxZoom": {
      "description": "Maximum zoom level. If omitted and h3Res is set, defaults to the zoom ceiling for that resolution so the user cannot zoom past the hex size.",
      "type": "number"
    },
    "minZoom": {
      "description": "Minimum zoom level. Prevents zooming out beyond this level.",
      "type": "number"
    },
    "latParam": {
      "description": "Canvas parameter name to emit the center latitude.",
      "type": "string"
    },
    "lngParam": {
      "description": "Canvas parameter name to emit the center longitude.",
      "type": "string"
    },
    "resParam": {
      "description": "Canvas parameter name to emit the current H3 resolution.",
      "type": "string"
    },
    "zoomParam": {
      "description": "Canvas parameter name to emit the current zoom level.",
      "type": "string"
    },
    "boundsParam": {
      "description": "Canvas parameter name to emit the viewport bounds as \"west,south,east,north\".",
      "type": "string"
    },
    "kRing": {
      "default": 0,
      "description": "K-ring radius around the center hex. 0 = center only. 1-6 = include surrounding rings.",
      "type": "integer",
      "minimum": 0,
      "maximum": 6
    },
    "kRingParam": {
      "description": "Canvas parameter name to emit a JSON array of all hex IDs in the k-ring (includes center).",
      "type": "string"
    },
    "showSearch": {
      "default": false,
      "description": "Show a geocoder search bar overlay on the map.",
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string",
      "type": "string"
    }
  },
  "description": "Interactive map that emits the H3 hex cell at the map center. Resolution can be fixed or auto-derived from zoom.\n\n## Example \u2014 auto-resolution, send on move\n\n```json\n{\n  \"type\": \"map-h3\",\n  \"props\": {\n    \"param\": \"hex_id\",\n    \"autoSend\": true,\n    \"sendOnMove\": true\n  }\n}\n```\n\n## Example \u2014 fixed resolution\n\n```json\n{\n  \"type\": \"map-h3\",\n  \"props\": {\n    \"param\": \"hex_id\",\n    \"h3Res\": 7,\n    \"centerLng\": -74,\n    \"centerLat\": 40.7\n  }\n}\n```"
}
~~~

## metric

Dashboard metric card with formatted value.

~~~json
{
  "type": "object",
  "properties": {
    "value": {
      "default": "",
      "type": "string"
    },
    "sql": {
      "description": "DuckDB SQL with {{udf_name}} and $param_name placeholders. Returns first column of first row.",
      "type": "string"
    },
    "label": {
      "type": "string"
    },
    "prefix": {
      "default": "",
      "type": "string"
    },
    "suffix": {
      "default": "",
      "type": "string"
    },
    "format": {
      "default": "compact",
      "description": "How to format the number. \"compact\" abbreviates large values (e.g. 1.2M, 45.3K, 2.5B). \"comma\" adds thousand separators (e.g. 1,234,567). \"none\" displays the raw value as-is.",
      "type": "string",
      "enum": [
        "compact",
        "comma",
        "none"
      ]
    },
    "decimals": {
      "default": 1,
      "type": "number"
    },
    "size": {
      "default": 36,
      "description": "Font size of the number in pixels. e.g. 24, 36, 48, 72, 96, 144. Default 36.",
      "type": "number"
    },
    "color": {
      "type": "string"
    },
    "style": {
      "type": "string"
    }
  },
  "description": "Metric card for dashboards. Shows a single large formatted value from SQL, $param substitution in value, or a static value.\n\n## Example \u2014 SQL\n\n```json\n{\n  \"type\": \"metric\",\n  \"props\": {\n    \"sql\": \"SELECT COUNT(*) FROM {{my_udf}}\",\n    \"label\": \"Total Records\",\n    \"format\": \"compact\"\n  }\n}\n```\n\n## Example \u2014 static / param\n\n```json\n{\n  \"type\": \"metric\",\n  \"props\": {\n    \"value\": \"$record_count\",\n    \"label\": \"Records\",\n    \"suffix\": \" rows\",\n    \"format\": \"comma\"\n  }\n}\n```"
}
~~~

## number-input

Number input with optional param sync.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the number input",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular number input.",
      "type": "string"
    },
    "placeholder": {
      "default": "Enter number...",
      "type": "string"
    },
    "defaultValue": {
      "default": 0,
      "type": "number"
    },
    "min": {
      "type": "number"
    },
    "max": {
      "type": "number"
    },
    "step": {
      "default": 1,
      "type": "number",
      "exclusiveMinimum": 0
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A numeric input that can optionally sync valid number values with canvas parameters. If param is provided, syncs with that parameter or form; otherwise works as a regular number input.\n\n## Example\n\n```json\n{\n  \"type\": \"number-input\",\n  \"props\": {\n    \"label\": \"Max price\",\n    \"param\": \"max_price\",\n    \"min\": 0,\n    \"max\": 1000,\n    \"step\": 50,\n    \"defaultValue\": 500\n  }\n}\n```"
}
~~~

## pdf-gallery-viewer

Gallery viewer with thumbnail rail, page preview, navigation, and PDF download from SQL or static pages.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the widget",
      "type": "string"
    },
    "sql": {
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return value, title, and image columns. Takes precedence over pages.",
      "type": "string"
    },
    "pages": {
      "description": "Static array of pages. Used when sql is not provided or when sql fails.",
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "value": {
            "anyOf": [
              {
                "type": "string"
              },
              {
                "type": "object",
                "propertyNames": {
                  "type": "string"
                },
                "additionalProperties": {}
              }
            ]
          },
          "title": {
            "type": "string",
            "description": "Title displayed under the thumbnail"
          },
          "image": {
            "type": "string",
            "description": "Image URL or base64 data URL used for thumbnail, preview, and PDF export"
          }
        },
        "required": [
          "value",
          "title",
          "image"
        ],
        "description": "A single page with value, title, and image."
      }
    },
    "defaultPageIndex": {
      "default": 0,
      "description": "Initial selected page index (0-based).",
      "type": "number"
    },
    "mode": {
      "default": "vertical",
      "description": "Layout mode. vertical places thumbnails on the left; horizontal places thumbnails on top.",
      "type": "string",
      "enum": [
        "vertical",
        "horizontal"
      ]
    },
    "thumbnailWidth": {
      "default": 120,
      "description": "Thumbnail card width in pixels.",
      "type": "number",
      "exclusiveMinimum": 0
    },
    "thumbnailHeight": {
      "default": 90,
      "description": "Thumbnail card height in pixels.",
      "type": "number",
      "exclusiveMinimum": 0
    },
    "previewHeight": {
      "default": 400,
      "description": "Preview pane height in pixels.",
      "type": "number",
      "exclusiveMinimum": 0
    },
    "pdfFileName": {
      "default": "document.pdf",
      "description": "Downloaded PDF file name.",
      "type": "string"
    },
    "downloadEnabled": {
      "default": true,
      "description": "If true, shows the download PDF button in the preview toolbar.",
      "type": "boolean"
    },
    "navigationEnabled": {
      "default": true,
      "description": "If true, shows previous and next page buttons in the preview toolbar.",
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"height: 100%; min-height: 480px\")",
      "type": "string"
    }
  },
  "description": "PDF/gallery viewer with thumbnail rail, full-page preview, navigation, and browser-side PDF download. Prefer sql for dynamic pages from UDF DataFrames; fall back to pages array for static data."
}
~~~

## scatter-chart

Scatter chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'x' and 'y'. Optional: 'series', 'size', 'label'."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "pointColor": {
      "default": "#E8FF59",
      "description": "Point color for single-series charts.",
      "type": "string"
    },
    "pointOpacity": {
      "default": 0.85,
      "description": "Point opacity from 0 to 1.",
      "type": "number"
    },
    "defaultPointSize": {
      "default": 70,
      "description": "Default point size when SQL does not return a size column.",
      "type": "number"
    },
    "pointStrokeWidth": {
      "default": 0.5,
      "description": "Outline width of points in pixels.",
      "type": "number"
    },
    "pointStrokeColor": {
      "default": "#111827",
      "description": "Outline color for points.",
      "type": "string"
    },
    "minBubbleSize": {
      "default": 10,
      "description": "Minimum rendered bubble size when using a size column.",
      "type": "number"
    },
    "maxBubbleSize": {
      "default": 160,
      "description": "Maximum rendered bubble size when using a size column.",
      "type": "number"
    },
    "showGrid": {
      "default": true,
      "description": "Show subtle grid lines behind points.",
      "type": "boolean"
    },
    "showLegend": {
      "default": true,
      "description": "Show legend when multiple series are present.",
      "type": "boolean"
    },
    "xAxisFontSize": {
      "default": 11,
      "description": "X-axis label font size in pixels.",
      "type": "number"
    },
    "yAxisFontSize": {
      "default": 11,
      "description": "Y-axis label font size in pixels.",
      "type": "number"
    },
    "xMin": {
      "description": "Fixed minimum value for x-axis.",
      "type": "number"
    },
    "xMax": {
      "description": "Fixed maximum value for x-axis.",
      "type": "number"
    },
    "yMin": {
      "description": "Fixed minimum value for y-axis.",
      "type": "number"
    },
    "yMax": {
      "description": "Fixed maximum value for y-axis.",
      "type": "number"
    },
    "animationMs": {
      "default": 300,
      "description": "Animation duration in milliseconds. 0 disables animation. Animation only plays on data changes, not on zoom/resize.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string.",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A scatter chart powered by DuckDB SQL. Query must return x and y numeric columns.\n\n## Example\n\n```json\n{\n  \"type\": \"scatter-chart\",\n  \"props\": {\n    \"sql\": \"SELECT price AS x, rating AS y FROM {{listings}}\",\n    \"title\": \"Price vs. Rating\"\n  }\n}\n```"
}
~~~

## slider

A slider that can optionally sync with canvas parameters. If param is provided, syncs with that parameter or form; otherwise works as a regular slider.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the slider",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular slider.",
      "type": "string"
    },
    "min": {
      "default": 0,
      "type": "number"
    },
    "max": {
      "default": 100,
      "type": "number"
    },
    "step": {
      "default": 1,
      "type": "number"
    },
    "defaultValue": {
      "default": 0,
      "type": "number"
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A slider that syncs with canvas parameters. Works standalone or nested inside a `form`. Broadcasts value changes on a debounced basis.\n\n## Example\n\n```json\n{\n  \"type\": \"slider\",\n  \"props\": {\n    \"label\": \"Max price\",\n    \"param\": \"max_price\",\n    \"min\": 0,\n    \"max\": 1000,\n    \"step\": 50,\n    \"defaultValue\": 500\n  }\n}\n```"
}
~~~

## sql-query

Named SQL source from a DuckDB query over S3 and canvas UDFs.

~~~json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "pattern": "^[a-zA-Z_][a-zA-Z0-9_]*$",
      "description": "Logical source name exposed to SQL widgets via {{name}}."
    },
    "sql": {
      "type": "string",
      "description": "DuckDB SQL. A source is a quoted s3:// path (a file, a glob or a folder ending in /) or a canvas UDF written {{udf}} or {{udf?key=value}}. $name placeholders take their values from params."
    },
    "params": {
      "description": "Values for the $name placeholders in sql, keyed by name: {\"year\": 2024}. A value may be a $param reference to a canvas parameter. A JSON object text is accepted too.",
      "anyOf": [
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        },
        {
          "type": "string"
        }
      ]
    },
    "limit": {
      "description": "Most rows returned, up to 10000. Accepts a $param reference.",
      "anyOf": [
        {
          "type": "integer",
          "exclusiveMinimum": 0,
          "maximum": 9007199254740991
        },
        {
          "type": "string"
        }
      ]
    }
  },
  "required": [
    "name",
    "sql"
  ],
  "description": "Runs one DuckDB query over S3 parquet files and canvas UDF results, lands the Parquet result in the browser's DuckDB and exposes it as a named SQL source. Any SQL widget in reach of this node (the same node, or one connected by an edge) references the result via {{name}}; children are rendered as given. The query waits until every $param referenced in params or limit has a value and re-runs when one changes.\n\n## Example\n\n```json\n{\n  \"type\": \"sql-query\",\n  \"props\": {\n    \"name\": \"top_sales\",\n    \"sql\": \"SELECT region, sum(amount) AS total FROM {{sales}} WHERE year = $year GROUP BY 1 ORDER BY 2 DESC\",\n    \"params\": { \"year\": \"$year\" },\n    \"limit\": 100\n  },\n  \"children\": [\n    { \"type\": \"sql-table\", \"props\": { \"sql\": \"SELECT * FROM {{top_sales}}\" } }\n  ]\n}\n```"
}
~~~

## sql-runner

Named SQL source for other SQL widgets.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{source_name}} and $param_name placeholders. The result becomes available to SQL widgets as {{name}}."
    },
    "name": {
      "type": "string",
      "pattern": "^[a-zA-Z_][a-zA-Z0-9_]*$",
      "description": "Logical source name exposed to SQL widgets via {{name}}."
    },
    "maxRows": {
      "default": 10000,
      "description": "Safety limit appended when the SQL has no LIMIT clause. Defaults to 10000.",
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    }
  },
  "required": [
    "sql",
    "name"
  ],
  "description": "Runs a DuckDB query and exposes its result as a named SQL source. Any SQL widget in reach of this node (the same node, or one connected by an edge) references the result via {{name}}; children are rendered as given.\n\n## Example\n\n```json\n{\n  \"type\": \"sql-runner\",\n  \"props\": {\n    \"name\": \"filtered_data\",\n    \"sql\": \"SELECT * FROM {{my_udf}} WHERE price < $max_price\",\n    \"maxRows\": 10000\n  },\n  \"children\": [\n    { \"type\": \"bar-chart\", \"props\": { \"sql\": \"SELECT category AS label, COUNT(*) AS value FROM {{filtered_data}} GROUP BY 1\" } }\n  ]\n}\n```"
}
~~~

## sql-table

Table rendered from a DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Example: SELECT * FROM {{my_udf}} LIMIT 100"
    },
    "title": {
      "description": "Table title displayed above",
      "type": "string"
    },
    "sortable": {
      "default": true,
      "description": "Allow sorting rows by clicking column headers",
      "type": "boolean"
    },
    "filterable": {
      "default": false,
      "description": "Show filter inputs below column headers",
      "type": "boolean"
    },
    "maxRows": {
      "default": 500,
      "description": "Safety limit appended when the SQL query has no LIMIT clause. Defaults to 500.",
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 8px; height: 400px\")",
      "type": "string"
    },
    "aiBuilderMode": {
      "default": false,
      "description": "Whether the AI chat is active. When true, shows the AI chat panel. AI actions require authentication.",
      "type": "boolean"
    },
    "aiPanel": {
      "default": "right",
      "description": "Side the AI chat panel is docked on when aiBuilderMode is true.",
      "type": "string",
      "enum": [
        "left",
        "right"
      ]
    },
    "showEditor": {
      "default": false,
      "description": "Show a collapsible editor panel for inspecting and editing the current value.",
      "type": "boolean"
    },
    "editorPosition": {
      "default": "bottom",
      "description": "Place the editor panel above or below the component.",
      "type": "string",
      "enum": [
        "top",
        "bottom"
      ]
    },
    "editorCollapsed": {
      "default": false,
      "description": "Whether the editor panel starts collapsed.",
      "type": "boolean"
    },
    "editorHeight": {
      "description": "Optional initial editor height in pixels. If omitted, height auto-fits the current content.",
      "type": "number"
    }
  },
  "required": [
    "sql"
  ],
  "description": "Renders the results of a DuckDB SQL query in a table similar to the UDF node Data Table. Supports {{udf_name}} placeholders and $param_name canvas parameters. Optional AI chat can author the SQL for you.\n\n## Example\n\n```json\n{\n  \"type\": \"sql-table\",\n  \"props\": {\n    \"sql\": \"SELECT * FROM {{my_udf}} WHERE city = $city LIMIT 100\",\n    \"title\": \"Results\",\n    \"sortable\": true,\n    \"maxRows\": 500\n  }\n}\n```"
}
~~~

## stacked-area-chart

Stacked area chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'label', 'series', and 'value' columns."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "areaOpacity": {
      "default": 0.6,
      "description": "Opacity of each stacked area from 0 to 1.",
      "type": "number"
    },
    "curveType": {
      "default": "smooth",
      "description": "Interpolation curve type.",
      "type": "string",
      "enum": [
        "linear",
        "smooth",
        "step"
      ]
    },
    "showGrid": {
      "default": true,
      "description": "Show subtle grid lines behind the chart.",
      "type": "boolean"
    },
    "showLegend": {
      "default": true,
      "description": "Show legend for stacked series.",
      "type": "boolean"
    },
    "showBrush": {
      "default": true,
      "description": "Show brush slider for range selection.",
      "type": "boolean"
    },
    "brushHeight": {
      "default": 30,
      "description": "Height of brush slider in pixels.",
      "type": "number"
    },
    "rotateLabels": {
      "default": true,
      "description": "Rotate x-axis labels by -45 degrees.",
      "type": "boolean"
    },
    "xAxisFontSize": {
      "default": 11,
      "description": "X-axis label font size in pixels.",
      "type": "number"
    },
    "yAxisFontSize": {
      "default": 11,
      "description": "Y-axis label font size in pixels.",
      "type": "number"
    },
    "beginAtZero": {
      "default": true,
      "description": "Force y-axis to start at zero.",
      "type": "boolean"
    },
    "yMin": {
      "description": "Fixed minimum y-axis value.",
      "type": "number"
    },
    "yMax": {
      "description": "Fixed maximum y-axis value.",
      "type": "number"
    },
    "bottomMargin": {
      "description": "Override bottom margin in pixels.",
      "type": "number"
    },
    "animationMs": {
      "default": 300,
      "description": "Animation duration in milliseconds. 0 disables animation. Animation only plays on data changes, not on zoom/resize.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string.",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A stacked area chart powered by DuckDB SQL. Query should return label, series, and value.\n\n## Example\n\n```json\n{\n  \"type\": \"stacked-area-chart\",\n  \"props\": {\n    \"sql\": \"SELECT month AS label, revenue AS value, category AS series FROM {{sales}} ORDER BY 1\",\n    \"title\": \"Revenue by Category\"\n  }\n}\n```"
}
~~~

## stacked-bar-chart

Stacked bar chart driven by DuckDB SQL query.

~~~json
{
  "type": "object",
  "properties": {
    "sql": {
      "type": "string",
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders. Must return 'label', 'series', and 'value' columns."
    },
    "title": {
      "description": "Chart title displayed above",
      "type": "string"
    },
    "horizontal": {
      "default": false,
      "description": "Render horizontal stacked bars.",
      "type": "boolean"
    },
    "showGrid": {
      "default": true,
      "description": "Show subtle grid lines behind bars.",
      "type": "boolean"
    },
    "showLegend": {
      "default": true,
      "description": "Show legend for stacked series.",
      "type": "boolean"
    },
    "rotateLabels": {
      "default": true,
      "description": "Rotate x-axis labels by -45 degrees.",
      "type": "boolean"
    },
    "xAxisFontSize": {
      "default": 11,
      "description": "X-axis label font size in pixels.",
      "type": "number"
    },
    "yAxisFontSize": {
      "default": 11,
      "description": "Y-axis label font size in pixels.",
      "type": "number"
    },
    "beginAtZero": {
      "default": true,
      "description": "Force value axis to start at 0.",
      "type": "boolean"
    },
    "bottomMargin": {
      "description": "Override bottom margin in pixels.",
      "type": "number"
    },
    "animationMs": {
      "default": 300,
      "description": "Animation duration in milliseconds. 0 disables animation. Animation only plays on data changes, not on zoom/resize.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string.",
      "type": "string"
    }
  },
  "required": [
    "sql"
  ],
  "description": "A stacked bar chart powered by DuckDB SQL. Query should return label, series, and value.\n\n## Example\n\n```json\n{\n  \"type\": \"stacked-bar-chart\",\n  \"props\": {\n    \"sql\": \"SELECT quarter AS label, revenue AS value, region AS series FROM {{sales}} ORDER BY 1\",\n    \"title\": \"Revenue by Region\"\n  }\n}\n```"
}
~~~

## text

Static or dynamic text display.

~~~json
{
  "type": "object",
  "properties": {
    "value": {
      "default": "",
      "description": "The text value to display. Supports $param_name and {{udf_name}} placeholders that are substituted before display.",
      "type": "string"
    },
    "sql": {
      "description": "DuckDB SQL query with {{udf_name}} and $param_name placeholders (e.g., SELECT COUNT(*) as count FROM {{my_udf}}). Returns first row's first column value. Highest priority.",
      "type": "string"
    },
    "variant": {
      "default": "default",
      "description": "Text style variant",
      "type": "string",
      "enum": [
        "default",
        "muted",
        "small",
        "large",
        "h1",
        "h2",
        "h3",
        "h4"
      ]
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "Displays text values. Can show static values, dynamic values from message parameters, or results from DuckDB SQL queries. Priority: sql > value.\n\n## Example \u2014 static / param\n\n```json\n{\n  \"type\": \"text\",\n  \"props\": {\n    \"value\": \"Selected city: $city\",\n    \"variant\": \"h3\"\n  }\n}\n```\n\n## Example \u2014 SQL\n\n```json\n{\n  \"type\": \"text\",\n  \"props\": {\n    \"sql\": \"SELECT COUNT(*) || ' records' FROM {{my_udf}}\",\n    \"variant\": \"muted\"\n  }\n}\n```"
}
~~~

## text-area

Multi-line text input with optional param sync.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the text area",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular text area.",
      "type": "string"
    },
    "placeholder": {
      "default": "Enter text...",
      "type": "string"
    },
    "defaultValue": {
      "default": "",
      "type": "string"
    },
    "submitMode": {
      "default": "type",
      "type": "string",
      "enum": [
        "type",
        "focus",
        "submit"
      ],
      "description": "Controls when the text area value is sent: type sends while typing, focus sends on blur, and submit sends only from the inline submit button or Enter key."
    },
    "debounceMs": {
      "default": 300,
      "type": "integer",
      "minimum": 0,
      "maximum": 9007199254740991
    },
    "rows": {
      "default": 4,
      "type": "integer",
      "minimum": 1,
      "maximum": 50
    },
    "maxLength": {
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "readOnly": {
      "default": false,
      "type": "boolean"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A multi-line text input that can optionally sync with canvas parameters. If param is provided, syncs with that parameter or form; otherwise works as a regular text area.\n\n## Example\n\n```json\n{\n  \"type\": \"text-area\",\n  \"props\": {\n    \"label\": \"Notes\",\n    \"param\": \"notes\",\n    \"placeholder\": \"Enter notes...\",\n    \"rows\": 4\n  }\n}\n```"
}
~~~

## text-input

Text input with optional param sync.

~~~json
{
  "type": "object",
  "properties": {
    "label": {
      "description": "Label text displayed above the input",
      "type": "string"
    },
    "param": {
      "description": "The canvas parameter name to sync with, or form field name if inside a Form component. If omitted, works as a regular input.",
      "type": "string"
    },
    "placeholder": {
      "default": "Enter value...",
      "type": "string"
    },
    "defaultValue": {
      "default": "",
      "type": "string"
    },
    "submitMode": {
      "default": "type",
      "type": "string",
      "enum": [
        "type",
        "focus",
        "submit"
      ],
      "description": "Controls when the input value is sent: type sends while typing, focus sends on blur, and submit sends only from the inline submit button or Enter key."
    },
    "debounceMs": {
      "default": 300,
      "type": "integer",
      "minimum": 0,
      "maximum": 9007199254740991
    },
    "disabled": {
      "default": false,
      "type": "boolean"
    },
    "type": {
      "default": "text",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"color: red; font-size: 16px\")",
      "type": "string"
    }
  },
  "description": "A text input field that can optionally sync with canvas parameters. If param is provided, syncs with that parameter or form; otherwise works as a regular input.\n\n## Example\n\n```json\n{\n  \"type\": \"text-input\",\n  \"props\": {\n    \"label\": \"Search\",\n    \"param\": \"search_query\",\n    \"placeholder\": \"Enter search term...\"\n  }\n}\n```"
}
~~~

## transformer

Execute JS in a sandbox, broadcast result to a param.

~~~json
{
  "type": "object",
  "properties": {
    "param": {
      "type": "string",
      "description": "Canvas parameter name to broadcast the result to."
    },
    "method": {
      "type": "string",
      "description": "JavaScript code string. Contains $param_name and {{udf_name}} references that are substituted before execution."
    },
    "maxRows": {
      "default": 10000,
      "description": "Row limit for UDF data queries. Defaults to 10000.",
      "type": "integer",
      "exclusiveMinimum": 0,
      "maximum": 9007199254740991
    }
  },
  "required": [
    "param",
    "method"
  ],
  "description": "Non-visual component that runs JavaScript in a sandboxed iframe and broadcasts the return value to a canvas param. Use $param_name to inject canvas param values and {{udf_name}} to inject UDF result rows. UDF data is substituted as a JSON object of column arrays. The method string must be a no-argument arrow function that explicitly returns a value.\n\n## Example\n\n```json\n{\n  \"type\": \"transformer\",\n  \"props\": {\n    \"param\": \"price_tier\",\n    \"method\": \"() => { const p = Number($max_price); if (p <= 100) return 'Budget'; if (p <= 300) return 'Mid-range'; return 'Luxury'; }\"\n  }\n}\n```"
}
~~~

## video

Display a video from a URL, base64 data URL, or signable storage path.

~~~json
{
  "type": "object",
  "properties": {
    "src": {
      "type": "string",
      "description": "Video URL, base64 data URL, or signable storage path (e.g., \"s3://bucket/clip.mp4\")"
    },
    "alt": {
      "description": "Accessible description of the video",
      "type": "string"
    },
    "objectFit": {
      "default": "contain",
      "description": "How the video fits its container",
      "type": "string",
      "enum": [
        "contain",
        "cover",
        "fill",
        "none",
        "scale-down"
      ]
    },
    "controls": {
      "default": true,
      "description": "Whether to show native playback controls",
      "type": "boolean"
    },
    "autoPlay": {
      "default": false,
      "description": "Whether the video starts playing automatically",
      "type": "boolean"
    },
    "loop": {
      "default": false,
      "description": "Whether the video loops after ending",
      "type": "boolean"
    },
    "muted": {
      "default": false,
      "description": "Whether the video is muted (required for autoplay in most browsers)",
      "type": "boolean"
    },
    "playsInline": {
      "default": true,
      "description": "Whether the video should play inline on mobile devices",
      "type": "boolean"
    },
    "poster": {
      "description": "Poster image URL shown before playback starts",
      "type": "string"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"border-radius: 8px\")",
      "type": "string"
    }
  },
  "required": [
    "src"
  ],
  "description": "Displays a video from a URL, base64 data URL, or signable storage path."
}
~~~

## widget-builder

Builds and renders a widget from a param-supplied or inline definition object.

~~~json
{
  "type": "object",
  "properties": {
    "defaultValue": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "object",
          "propertyNames": {
            "type": "string"
          },
          "additionalProperties": {}
        }
      ],
      "description": "Widget definition to render. Use \"$param_name\" to read from a canvas param, or provide a literal { type, props } object."
    },
    "showEditor": {
      "default": true,
      "description": "Show a collapsible JSON editor panel for inspecting/editing the widget definition.",
      "type": "boolean"
    },
    "editorCollapsed": {
      "default": true,
      "description": "Whether the editor panel starts collapsed.",
      "type": "boolean"
    },
    "editorHeight": {
      "description": "Optional initial height in pixels. If omitted, height auto-fits JSON line count.",
      "type": "number"
    },
    "style": {
      "description": "Inline CSS styles as a plain CSS string (e.g., \"padding: 8px\")",
      "type": "string"
    },
    "aiBuilderMode": {
      "default": true,
      "description": "Whether the AI widget builder is active. When true, shows the AI panel. AI actions require authentication.",
      "type": "boolean"
    },
    "aiModel": {
      "description": "AI model used by the widget builder. Defaults to Claude Sonnet.",
      "default": "Claude Sonnet 5.5",
      "type": "string",
      "enum": [
        "Claude Opus 5.5",
        "Claude Sonnet 5.5",
        "Claude Haiku 5.5",
        "GLM 5.3",
        "GPT OSS 120B",
        "Kimi K3",
        "GPT-6.1 Sol",
        "GPT-6 Astra",
        "Gemini 3.8 Flash",
        "Gemini 3 Flash Preview",
        "Gemini 3.1 Pro Preview"
      ]
    },
    "aiPanel": {
      "default": "right",
      "description": "Position of the AI panel when aiBuilderMode is true. 'top'/'bottom' show a compact input bar above/below the widget. 'left'/'right' show a full chat panel as a side column.",
      "type": "string",
      "enum": [
        "top",
        "bottom",
        "left",
        "right"
      ]
    },
    "allowedWidgetTypes": {
      "default": "all",
      "description": "Comma-separated list of widget types that may be rendered (e.g. \"div,text,text-input\"). Use \"all\" to allow every type.",
      "type": "string"
    },
    "initialPrompt": {
      "description": "When set and aiBuilderMode is true, this prompt is automatically submitted to the AI on first load.",
      "type": "string"
    }
  },
  "required": [
    "defaultValue"
  ],
  "description": "Renders a widget definition received via a canvas param or inline. Use \"$param_name\" to render whatever a dropdown (or other sender) broadcasts. Set showEditor to enable a live JSON editor panel.\n\n## Example \u2014 from param\n\n```json\n{\n  \"type\": \"widget-builder\",\n  \"props\": {\n    \"defaultValue\": \"$widget_definition\",\n    \"showEditor\": true\n  }\n}\n```\n\n## Example \u2014 inline definition\n\n```json\n{\n  \"type\": \"widget-builder\",\n  \"props\": {\n    \"defaultValue\": {\n      \"type\": \"metric\",\n      \"props\": { \"sql\": \"SELECT COUNT(*) FROM {{my_udf}}\", \"label\": \"Total rows\" }\n    },\n    \"showEditor\": false\n  }\n}\n```"
}
~~~
