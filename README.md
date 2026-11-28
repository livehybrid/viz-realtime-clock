# viz-realtime-clock

A Splunk app shipping **two** Dashboard Studio custom visualizations with an
aviation-grade dark aesthetic:

- **Realtime Clock** — a real-time **analog** clock.
- **Digital Clock** — a seven-segment **LCD-style** digital clock.

Built for the
[AirspaceWatch Splunk Dashboard Contest 2026](https://www.splunk.com/) entry.

![Realtime Clock screenshot](appserver/static/visualizations/realtime_clock/preview.png)

## Features

### Realtime Clock (analog)

- Smooth-sweep second hand driven by `requestAnimationFrame` (sub-second
  precision, never out of sync with the wall clock).
- Optional **digital time** and **date** display below the dial.
- **UTC** or **local browser timezone** rendering.
- All colours configurable (face, hour/minute hand, second hand, ticks).
- Optional neon glow on the second hand & centre cap.
- HiDPI / Retina aware (canvas resized to `devicePixelRatio`).
- Auto-resizes inside Dashboard Studio grid cells.

### Digital Clock (seven-segment)

- Authentic seven-segment digit rendering with an optional **ghost segment**
  layer for the classic LCD look.
- **12 / 24-hour** modes (AM/PM indicator in 12-hour mode).
- Blinking colon (once per second), toggleable.
- **local**, **UTC**, or any **IANA** timezone (e.g. `Europe/London`).
- Optional seconds pair, date line, and phosphor glow.
- Configurable digit and background colours; HiDPI aware and auto-resizing.

Default palette matches **AirspaceWatch**:

| Element              | Colour      |
| -------------------- | ----------- |
| Face                 | `#050810`   |
| Hour / minute hands  | `#6aa3f8`   |
| Second hand & ticks  | `#00d4aa`   |

## Repo layout

```
viz-realtime-clock/
├── app.manifest
├── default/
│   ├── app.conf
│   └── visualizations.conf
├── metadata/
│   └── default.meta
├── README/
│   ├── savedsearches.conf.spec
│   └── visualizations.conf.spec
├── appserver/static/visualizations/realtime_clock/   # analog clock
│   ├── src/
│   │   └── visualization_source.js     # main viz code
│   ├── visualization.js                # built output (shim by default)
│   ├── formatter.html                  # classic-viz formatter
│   ├── webpack.config.js
│   ├── package.json
│   └── .babelrc
├── appserver/static/visualizations/digital_clock/    # seven-segment clock
│   ├── visualization.js                # self-contained studio_visualization
│   └── config.json                     # options schema / editor config
└── README.md
```

## Build

```bash
cd appserver/static/visualizations/realtime_clock
npm install
npm run build
```

This produces a single Babel-transpiled, AMD-wrapped bundle at
`visualization.js`, ready for Splunk to pick up via RequireJS.

> The repo also ships with a tiny `visualization.js` **shim** that defers to
> `src/visualization_source.js` directly. That means the viz will *load* even
> before you run the build — handy for local iteration. Always run `npm run
> build` before packaging for SplunkBase.

## Install in Splunk

### Option A — drop in `$SPLUNK_HOME/etc/apps/`

```bash
# from the repo root
rsync -a apps/viz-realtime-clock/ $SPLUNK_HOME/etc/apps/viz-realtime-clock/
$SPLUNK_HOME/bin/splunk restart
```

### Option B — package & upload

```bash
cd apps
tar --exclude='node_modules' --exclude='*.tgz' \
    -czf viz-realtime-clock-1.0.0.tar.gz viz-realtime-clock
```

Then upload via **Manage Apps → Install app from file** in Splunk Web.

Run **Splunk AppInspect** before uploading to SplunkBase:

```bash
splunk-appinspect inspect viz-realtime-clock-1.0.0.tar.gz \
    --mode precert --included-tags cloud
```

## Use in a Dashboard Studio dashboard

In the dashboard definition JSON (or via the UI: **Add → Custom → Realtime
Clock**) reference the viz by its fully-qualified ID:

```json
{
    "visualizations": {
        "clock_viz_1": {
            "type": "splunk.viz-realtime-clock.realtime_clock",
            "title": "Local Time",
            "dataSources": {
                "primary": "clock_ds"
            },
            "options": {
                "clockFaceColor": "#050810",
                "handColor": "#6aa3f8",
                "secondHandColor": "#00d4aa",
                "tickColor": "#00d4aa",
                "showDigital": true,
                "showDate": true,
                "showGlow": true,
                "timezone": "local"
            }
        }
    },
    "dataSources": {
        "clock_ds": {
            "type": "ds.search",
            "options": {
                "query": "| makeresults | eval _time=now() | table _time",
                "queryParameters": { "earliest": "-1m", "latest": "now" }
            }
        }
    }
}
```

The search is optional and intentionally trivial: the shipped viz draws from
the browser clock (`Date.now()`) and does not read the search result. If you
do bind one, make sure it always returns a row: when a bound search returns
zero rows, Dashboard Studio shows its own no-results placeholder instead of the
clock.

## Classic SimpleXML

Not supported. The viz is registered as `framework_type = studio_visualization`,
which only Dashboard Studio loads.

## Formatting properties

Options with the wrong type (for example `showDigital: "false"` as a string, or
a number as a colour or timezone) fall back to their defaults.

See [`README/visualizations.conf.spec`](README/visualizations.conf.spec) for
the authoritative list. Quick reference:

| Property          | Type      | Default     | Notes                              |
| ----------------- | --------- | ----------- | ---------------------------------- |
| `clockFaceColor`  | color     | `#050810`   | Background of the dial             |
| `handColor`       | color     | `#6aa3f8`   | Hour & minute hands                |
| `secondHandColor` | color     | `#00d4aa`   | Second hand + centre cap           |
| `tickColor`       | color     | `#00d4aa`   | Tick marks                         |
| `showDigital`     | boolean   | `true`      | Show `HH:MM:SS` under the dial     |
| `showDate`        | boolean   | `true`      | Show `WED 21 May 2026`             |
| `showGlow`        | boolean   | `true`      | Neon glow on the second hand       |
| `timezone`        | string    | `local`     | `local`, `utc` or an IANA zone     |

## Development tips

- The viz code is pure ES5 — no framework, no JSX, no async. Easiest possible
  surface area for Splunk's AMD/RequireJS loader.
- Open browser devtools while a panel is selected — any thrown errors will
  appear there, not in `splunkd.log`.
- If you change `visualizations.conf` you must **restart Splunk** (or `debug/refresh`).
- If the viz panel stays blank: hard-refresh the browser to bust the static
  asset cache (`appserver/static/` is aggressively cached).

## License

Apache 2.0.

## Credits

- Built for the **AirspaceWatch** entry to the Splunk Dashboard Contest 2026.
- Scaffold inspired by [rcastley/splunk-custom-visualizations](https://github.com/rcastley/splunk-custom-visualizations).

## Requirements

- Splunk Enterprise 10.4 or later (or Splunk Cloud) with Dashboard Studio. CI tests
  10.4 and the newest 10.6; for an older Splunk, use the last release that supported it.
- On Splunk **Enterprise** the Dashboard Studio custom-visualization framework is
  behind a feature flag. Enable it once (then restart Splunk Web):

  ```
  # $SPLUNK_HOME/etc/system/local/web-features.conf
  [feature:dashboard_studio]
  activate_studio_extension_framework = true
  ```

  Without it, dashboards show a spinner where the clock should be.
