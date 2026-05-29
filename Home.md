# Cepheus

Container escape scenario modeler. A POSIX shell enumerator captures a
container's security posture; a Python engine matches it against 65 known
escape techniques, builds scored attack chains, and reports prioritized
findings as terminal tables, JSON, SARIF, MITRE ATT&CK layers, or HTML.

It runs as a CLI, a CI gate, a Kubernetes admission webhook, and a cluster
fleet scanner, and ships an offline viewer for the SARIF it produces.

This wiki is the navigable reference. Source and in-repo docs live at
[github.com/Su1ph3r/Cepheus](https://github.com/Su1ph3r/Cepheus).

## Getting started

- [Installation](Installation) — container, binary, Homebrew, Scoop, pip, source.
- [Quick Start](Quick-Start) — capture a posture and read your first report.

## Using Cepheus

- [CLI Reference](CLI-Reference) — every command, flag, and exit code.
- [Output Formats](Output-Formats) — terminal, JSON, SARIF, MITRE, HTML, and the finding fields.
- [Live Verification](Live-Verification) — confirm matched techniques against a running container.
- [SARIF Web Viewer](Web-Viewer) — the offline findings explorer.

## Integrations

- [CI Integration](CI-Integration) — the `ci` gate, the GitHub Action, and Code Scanning.
- [Kubernetes Admission Webhook](Kubernetes-Admission-Webhook) — block risky pods at admission.
- [Fleet Operations](Fleet-Operations) — scan every pod in a cluster and track drift.

## Reference

- [Technique Catalog](Technique-Catalog) — the 65 techniques by category.
- [Compliance Crosswalk](Compliance-Crosswalk) — CIS / NIST 800-190 / PCI DSS mappings.
- [Scoring & Configuration](Scoring-and-Configuration) — the scoring model and every setting.
- [Architecture](Architecture) — the enumerator/engine pipeline.
- [Threat Model](Threat-Model) — trust boundaries and mitigations.
- [Troubleshooting](Troubleshooting) — common failures and fixes.
