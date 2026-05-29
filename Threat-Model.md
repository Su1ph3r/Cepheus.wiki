# Threat Model

Cepheus is a defensive tool that processes attacker-influenceable input in several places; this page records the trust boundaries and the mitigations at each.

Full document: [docs/THREATMODEL.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/THREATMODEL.md).

## Trust boundaries

### Untrusted posture JSON (`analyze` / `ci` / `diff`)

A posture file — or a scanned image's enumeration — can be attacker-shaped: hostnames, kernel strings, env values, mount paths. Mitigations: Pydantic validation at the boundary; the SARIF code-fence sanitizer (`output/sarif.py:_sanitize_for_code_fence`) collapses any run of 3+ backticks so posture-derived PoC text cannot break out of its embedding fence and inject markdown into GitHub Code Scanning; the hostname is `quote(...)`-encoded into the SARIF `container://` URI; the HTML report renders through Jinja `autoescape=True`.

### Untrusted SARIF in the web viewer (`web/index.html`)

The offline viewer is built to open arbitrary, possibly third-party SARIF files. Mitigations: all SARIF-derived content is inserted via `textContent` / `createTextNode`, never `innerHTML`; the one attribute sink (`helpUri` → `href`) is scheme-validated to http(s), making any `javascript:` or `data:` URI inert; numeric properties are coerced via `numOrNull` so malformed values cannot crash rendering. Pure helpers are unit-tested in `web/viewer.test.js`.

### kubectl / cluster (`fleet scan`)

User-supplied namespace, selector, context, and kubeconfig flow into a kubectl invocation. Mitigations: the command is built as an argv list passed to `subprocess.run` with no shell, so each value follows its own flag and a value beginning with `-` is consumed as a flag value rather than parsed as a new flag. `shutil.which` guards the binary.

### Admission webhook `/validate`

The webhook receives AdmissionReview requests over TLS. Mitigations: server-side TLS with a 1.2 floor; optional mTLS (`--client-ca`) that requires and verifies the kube-apiserver client cert; request body capped at 1 MiB; fail-open versus fail-closed is explicit; a notifier failure can never turn a deny into an admit, because dispatch is off the decision path on exception-wrapped daemon threads; the per-pod `cepheus.io/policy` label can only weaken enforcement, grants no privilege beyond what `securityContext` already exposes, and falls back to `enforce` for unknown values. Residual: without mTLS the endpoint trusts network reachability — a caller that reaches the TLS port could trigger rate-bounded notifications but cannot affect a real pod's admission. NetworkPolicy scoping to the apiserver is the recommended complement; mTLS closes it directly.

### Notifier outbound URLs (Slack / PagerDuty / generic webhook)

Operator-supplied endpoints POSTed to on deny/warn. Mitigations: outbound-only with no inbound surface; best-effort and rate-limited per decision, with DENY given an independent higher ceiling so a WARN flood cannot starve deny alerts; webhook URLs are redacted to scheme+host in logs (`_redact`).

### Node-kernel Kubernetes API client (`--node-kernel-lookup`)

The webhook optionally reads Node objects via the in-cluster API for kernel-CVE gating. Mitigations: CA-pinned TLS with no system-trust fallback; hostname verification; a no-redirect handler prevents replaying the ServiceAccount bearer token to another host; the SA token is re-read per request (rotation-safe); the API host/port env vars are regex-validated; least-privilege RBAC (`nodes: list` only).

### Update channel (`update [--apply]`)

Mitigations: the version check is an unauthenticated GET to a hardcoded GitHub API host with a 2 MiB read cap and a strict tag regex; `is_newer` returns False on any unparseable input, so it never raises a spurious "out of date". `--apply` shells to the detected package manager (pipx/pip/brew/scoop) only after an interactive confirmation; binary or unknown installs are never auto-replaced.

### Release / supply chain

Artifacts are built in CI and published to GitHub Releases, GHCR, PyPI, Homebrew, and Scoop. Current state: SHA256SUMS are published with releases, and the pipeline gates the PyPI publish behind durable GitHub Release assets. Artifact signing (cosign / SLSA provenance) is not yet implemented and is the top supply-chain item in the proposed external-audit scope.

## Accepted 1.0 risks

- The technique DB ships inside the wheel/binary; there is no independent signed technique-DB channel in 1.0. Updating Cepheus updates the DB.
- The notifier rate buckets are intentionally lossy under sustained bursts (best-effort delivery). Operators relying on notifications for detection should also consume the admission server logs.

## Related

- [Architecture](Architecture) — where the admission webhook, fleet scanner, and web viewer sit in the pipeline.
- [Compliance Crosswalk](Compliance-Crosswalk) — control mappings carried in SARIF, the HTML report, and the viewer.
