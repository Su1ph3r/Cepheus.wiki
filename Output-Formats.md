# Output Formats

What `analyze`, `ci`, and `verify` emit, and the exact field names a consumer reads.

`analyze`, `ci`, and `verify` render to terminal tables, JSON, or SARIF 2.1.0. `analyze` additionally emits HTML and MITRE ATT&CK Navigator layers. SARIF is the default for `ci` because GitHub Code Scanning ingests it directly.

| Format | analyze | ci | verify | diff | Notes |
|---|---|---|---|---|---|
| `terminal` | yes (default) | `text` | yes (default) | yes (default) | Human-readable table. |
| `json` | yes | yes | yes | yes | Machine-readable report. |
| `sarif` | yes | yes (default) | yes | — | SARIF 2.1.0 for Code Scanning. |
| `mitre` | yes | — | — | — | ATT&CK Navigator layer JSON. |
| `html` | yes | — | — | — | Standalone HTML report (needs the `html` extra). |

`ci`'s format names differ: `sarif` (default), `json`, `text`. Selecting `text` writes terminal-style content to the file — not a JSON dump. See [CLI Reference](CLI-Reference).

## Terminal

The default for `analyze`, `verify`, and `diff`. Findings are rendered as Rich tables, ranked highest-score-first. For `verify`, the table has Outcome / Severity / Technique / Exit columns, color-coded by outcome (CONFIRMED red, NOT_CONFIRMED green, NO_VERIFIER yellow, ERROR magenta), followed by a count summary.

## JSON

The stable machine-readable report. For `verify`, the JSON payload is:

```json
{
  "container_id": "...",
  "summary": { "confirmed": 0, "not_confirmed": 0, "no_verifier": 0, "error": 0, "total": 0 },
  "results": [
    { "technique_id": "...", "technique_name": "...", "severity": "...",
      "outcome": "...", "exit_code": 0, "stderr": "..." }
  ]
}
```

The full `analyze`/`ci` JSON contract is documented at [docs/API.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/API.md).

## SARIF 2.1.0

Built by [src/cepheus/output/sarif.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/output/sarif.py). One `run` with `tool.driver` describing Cepheus, a deduplicated `rules` set (one per unique technique appearing in any chain), and `results` (one per ranked chain).

Cepheus severity maps to SARIF `level`: CRITICAL and HIGH collapse to `error`, MEDIUM to `warning`, LOW to `note`. The exact Cepheus severity survives in `result.properties.severity`.

### Result `properties` keys

Emitted on every result (one per chain):

| Key | Meaning |
|---|---|
| `composite-score` | The chain's composite score. |
| `reliability-score` | Reliability sub-score. |
| `stealth-score` | Stealth sub-score. |
| `confidence-score` | Confidence sub-score. |
| `chain-id` | Stable chain identifier (also the `partialFingerprints` `chainFingerprint/v1`). |
| `chain-length` | Number of steps in the chain. |
| `severity` | The exact Cepheus severity (`low`/`medium`/`high`/`critical`), not the collapsed SARIF level. |
| `impact` | The end-state an attacker reaches. Falls back to a severity-derived statement when the lead technique has no curated impact. |
| `affected-components` | Container plus the distinct subsystems the chain abuses, in chain order. |
| `techniques` | The technique IDs in the chain, in order. |

### Rule `properties` keys

On each rule (`reportingDescriptor`). Always present:

| Key | Meaning |
|---|---|
| `tags` | `["security", "container-escape", <category>]`, plus `"cve"` when the technique carries a CVE. |
| `security-severity` | GitHub's 0–10 score: `9.5` critical, `8.0` high, `5.5` medium, `2.5` low. |
| `precision` | `"high"`. |
| `remediation` | Operator recommendation, enriched with the container-runtime flag that closes the primitive when one exists. Never empty. |

Emitted only when populated (absence means "not mapped," never "no control applies"):

| Key | Meaning |
|---|---|
| `impact` | The technique's curated impact statement. |
| `cve` | The associated CVE identifier. |
| `mitre-attack` | MITRE ATT&CK technique reference(s). |
| `cis-kubernetes-benchmark` | CIS Kubernetes Benchmark control references. |
| `nist-800-190` | NIST SP 800-190 control references. |
| `pci-dss` | PCI DSS v4 control references. |

The compliance crosswalk is detailed at [Compliance Crosswalk](Compliance-Crosswalk).

### Run-level `properties`

`posture-hostname`, `posture-kernel`, `techniques-checked`, `techniques-matched`.

### Verify SARIF

`cepheus verify --format sarif` emits its own SARIF: one result per verified technique (not per chain), so verifier outcomes upload to Code Scanning alongside the static-analysis SARIF. The result `level` reflects the outcome — CONFIRMED `error`, NOT_CONFIRMED `note`, NO_VERIFIER `warning`, ERROR `warning`. Verify-result `properties` are `verifier-outcome`, `verifier-exit-code`, and `severity`. The fingerprint (`verifyFingerprint/v1`) is `technique-id:outcome`, so a changed outcome (e.g. after a cap drop) opens a new finding instead of reusing the old one.

## What a reviewer reads per finding

Each finding carries the data to triage it without re-running the tool:

- **Severity** — `result.properties.severity` (and the SARIF `level`).
- **Affected component(s)** — `result.properties.affected-components`: the container plus the abused subsystems (Linux capabilities, host mounts / filesystem, host kernel, container runtime / orchestrator, exposed secrets / metadata, or multiple subsystems).
- **Impact** — `result.properties.impact`: the consequence an attacker achieves.
- **Recommendation** — the rule's `properties.remediation`, including the runtime flag that closes the primitive.

These same fields drive the HTML report and the web viewer.

## MITRE ATT&CK layer

`analyze --format mitre` writes a MITRE ATT&CK Navigator layer JSON. Load it in [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) to see the techniques highlighted on the matrix.

## HTML

`analyze --format html` writes a standalone HTML report. It requires the `html` extra (`pip install 'cepheus-engine[html]'`); without jinja2 the command exits `1` with an install hint. See [Installation](Installation) and [Troubleshooting](Troubleshooting).

## Consumers

- [SARIF Web Viewer](Web-Viewer) — drop a SARIF report into the offline explorer.
- [CI Integration](CI-Integration) — upload `ci` SARIF to GitHub Code Scanning.
