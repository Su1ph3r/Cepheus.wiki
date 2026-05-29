# SARIF Web Viewer

A self-contained, offline viewer for Cepheus SARIF reports. Open it in a browser, drop a report, and explore findings and chain graphs — no server, no network, nothing leaves the page.

The viewer lives at [web/](https://github.com/Su1ph3r/Cepheus/tree/main/web). It reads SARIF 2.1.0 produced by `cepheus analyze` (or `cepheus ci`, `cepheus verify`).

## Open it

Produce a report:

```sh
cepheus analyze posture.json --format sarif --output report.sarif
```

Open `web/index.html` and drop `report.sarif` onto the page:

```sh
open web/index.html        # macOS
xdg-open web/index.html    # Linux
start web\index.html       # Windows
```

A sample report ships at `web/sample-report.sarif` (generated from the K8s Goat T1-system-monitor fixture) so you can confirm the viewer works before producing your own scan.

Everything runs client-side: no server, no CDN, no web fonts, no analytics, no external fetches. System font stacks only. Ships with light and dark themes.

## Layout

The left pane is the findings table, sorted by severity — one row per Cepheus chain (`runs[0].results[]`), each with its composite score. Summary stats above it count critical / high / medium / low findings. Click a row to open the detail panel and chain graph on the right.

The detail panel shows severity, affected component(s), impact, and recommendation up top, then the message, the reliability / stealth / confidence sub-scores, the compliance crosswalk, and the technique reference URL. The chain graph is a left-to-right ordered node graph of the techniques in the selected chain.

## Filtering

- Free-text search at the top of the left pane is a multi-token AND match across rule id, title, technique ids, chain id, message, impact, recommendation, affected components, and compliance ids.
- The severity dropdown narrows to critical / high / medium / low / info. Cepheus emits the exact severity per result; third-party SARIF without it maps `level` error to high, warning to medium, note to low, none to info.

## Third-party SARIF

The viewer loads any SARIF 2.1.0 file, but the chain graph depends on Cepheus's `properties.techniques` and `properties.chain-id` extensions. Third-party SARIF without them renders as single-node "chains" of the rule id alone.

## Structure and tests

- `index.html` — markup plus inline CSS.
- `viewer.js` — pure, DOM-free SARIF helpers, unit-tested.
- `viewer-ui.js` — DOM rendering; all report-derived content is inserted via `textContent` / `createElement`, never `innerHTML`.

Run the unit tests:

```sh
node --test "web/**/*.test.js"
```

## Screenshots

The repo ships rendered screenshots:

- `web/screenshots/viewer-dark.webp`
- `web/screenshots/viewer-light.webp`

## See also

- [web/](https://github.com/Su1ph3r/Cepheus/tree/main/web) — the viewer source.
- [Output Formats](Output-Formats) — the SARIF schema and finding fields.
- [CI Integration](CI-Integration) — produce SARIF in a pipeline.
- [Live Verification](Live-Verification) — verify outcomes also render as SARIF.
