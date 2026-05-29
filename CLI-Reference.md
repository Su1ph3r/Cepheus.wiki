# CLI Reference

Every `cepheus` command, its options, defaults, and exit codes — taken from [src/cepheus/cli.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/cli.py).

The binary is `cepheus`. Running it with no arguments prints help. `--version` / `-V` prints `cepheus <version>` and exits.

| Command | Purpose |
|---|---|
| [`analyze`](#analyze) | Analyze a posture JSON and report escape chains. |
| [`ci`](#ci) | Enumerate + analyze + gate a build; emits SARIF by default. |
| [`verify`](#verify) | Run live probes against a container to confirm matched techniques. |
| [`enumerate`](#enumerate) | Capture posture JSON from a running container or an image. |
| [`diff`](#diff) | Compare two postures and report what changed. |
| [`fleet scan`](#fleet-scan) / [`fleet diff`](#fleet-diff) | Scan every pod in a cluster; track drift. |
| [`admission-server`](#admission-server) | Run as a Kubernetes ValidatingAdmissionWebhook. |
| [`update`](#update) | Check for (and optionally apply) a newer release. |
| [`notify`](#notify) | Send a one-off alert through a configured channel. |
| [`techniques`](#techniques) | Browse the technique database. |

---

## analyze

Analyze a container posture JSON file and identify escape paths.

```sh
cepheus analyze POSTURE_FILE [OPTIONS]
```

`POSTURE_FILE` is a posture JSON produced by `enumerate`.

| Option | Default | Description |
|---|---|---|
| `--format`, `-f` | `terminal` | Output format: `terminal`, `json`, `mitre`, `html`, `sarif`. |
| `--min-severity`, `-s` | `low` | Minimum severity to show: `low`, `medium`, `high`, `critical`. |
| `--llm` | off | Enable LLM enrichment (requires the `llm` extra and an API key). |
| `--output`, `-o` | stdout | Write report to file. |
| `--executive-summary` | off | Generate an LLM executive summary (requires `--llm`). |

With `--format terminal` (the default) and `-o` set, `analyze` also writes a JSON report to the file — the documented v0.3.x back-compat shortcut. To force a different on-disk format, pass `--format` explicitly. See [Output Formats](Output-Formats).

`--executive-summary` without `--llm` prints a warning and skips the summary. `--llm` without the extra or without a key degrades gracefully with a warning; the report still renders. See [Troubleshooting](Troubleshooting).

**Exit codes:** `0` on success. `1` if the file is not found, is invalid JSON, fails posture-shape validation (missing `kernel` / `runtime`), or fails model validation. `2` if `--output` is a directory or its parent directory does not exist. HTML format without the `html` extra exits `1`.

---

## ci

CI gate: enumerate + analyze + (optionally) compare against a baseline.

```sh
cepheus ci TARGET [OPTIONS]
```

`TARGET` is either an image reference (e.g. `nginx:latest`) or a path to a posture JSON from a previous `enumerate` run. If the path exists on disk as a file and parses as a posture, it is read as a posture; otherwise it is treated as an image and enumerated in an ephemeral container.

| Option | Default | Description |
|---|---|---|
| `--baseline`, `-b` | none | Path to a previous Cepheus report (JSON or SARIF). With `--fail-on-new`, fail on chains absent from this baseline. |
| `--max-severity`, `-m` | none | Fail if any chain is at this severity or higher: `low`, `medium`, `high`, `critical`. No severity gate by default. |
| `--fail-on-new` | off | Fail if any chain is present in the scan but not in `--baseline`. Requires `--baseline`. |
| `--format`, `-f` | `sarif` | Output format: `sarif`, `json`, `text`. |
| `--output`, `-o` | stdout | Write report to file (recommended for CI). |
| `--runtime`, `-r` | `docker` | Container runtime for image-based enumeration: `docker` or `podman`. |

No LLM enrichment runs in `ci` — it is fast and deterministic with no API-key handling. The report is rendered regardless of the gate result, so operators get the report even when the build fails. With `--format text -o`, the file receives text content, not JSON (unlike `analyze`'s back-compat shortcut).

**Exit codes:** `0` pass. `1` gate tripped (severity gate or baseline regression). `2` usage/IO error — `--fail-on-new` without `--baseline`, an unreadable baseline, `--output` problems. Enumerator failure or invalid posture from the enumerator exits `1`.

---

## verify

Live verification of matched techniques against a running container.

```sh
cepheus verify --container-id ID [OPTIONS]
```

For each matched technique with a `verify_command`, runs the command inside the container and classifies the outcome as CONFIRMED, NOT_CONFIRMED, NO_VERIFIER, or ERROR. Probes are best-effort non-destructive; the verifier never exploits. See [Live Verification](Live-Verification).

| Option | Default | Description |
|---|---|---|
| `--container-id`, `-c` | required | Running container ID or name to verify against. |
| `--posture`, `-p` | none | Path to a posture JSON for this container. If omitted, runs `enumerate` against the container first. |
| `--all-critical` | off | Verify only techniques of severity `critical` or `high`. Default verifies all matched techniques. |
| `--technique`, `-t` | none | Verify only these technique IDs (repeatable). Combines with `--all-critical` via OR. |
| `--runtime`, `-r` | `docker` | Container runtime for `exec` calls: `docker` or `podman`. |
| `--timeout` | `10` | Per-verifier wall-clock cap in seconds (kills runaway probes). |
| `--parallel`, `-j` | `0` | Probes to run concurrently. `0` auto-selects `min(8, matched_techniques)`. `1` is fully sequential. |
| `--format`, `-f` | `terminal` | Output format: `terminal`, `json`, `sarif`. |
| `--output`, `-o` | stdout | Write verification report to file. |

**Exit codes:** `0` if at least one technique is CONFIRMED (the container has a confirmed escape primitive), `1` otherwise — grep semantics, where `0` means "found something." For a "exit 0 = hardened" gate, invert in the calling script (`cepheus verify ... || ship_safely`).

---

## enumerate

Run the enumerator script inside a container and retrieve the posture JSON.

```sh
cepheus enumerate (--container-id ID | --image REF) [OPTIONS]
```

Provide exactly one of `--container-id` or `--image`.

| Option | Default | Description |
|---|---|---|
| `--container-id`, `-c` | none | Running container ID or name. |
| `--image`, `-i` | none | Image reference (e.g. `nginx:latest`) — spins up an ephemeral container. |
| `--runtime`, `-r` | `docker` | Container runtime: `docker` or `podman`. |
| `--output`, `-o` | stdout | Save posture JSON to file. |

The enumerator subprocess is capped at 120s wall-clock (image-pull time counts against this). A clean exit with empty output fails loudly rather than producing a silent zero-finding scan.

**Exit codes:** `2` on bad invocation (both or neither of `--container-id` / `--image`). `1` on enumerator subprocess failure, timeout, runtime binary not found in PATH, empty enumerator output, or invalid JSON from the enumerator. `2` if `--output` is a directory or its parent is missing.

---

## diff

Compare two posture files and show security changes.

```sh
cepheus diff BEFORE_FILE AFTER_FILE [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--format`, `-f` | `terminal` | Output format: `terminal` or `json`. |
| `--output`, `-o` | stdout | Write diff report to file. |

Both files are loaded with the same posture validation as `analyze`.

**Exit codes:** `1` if either file is missing, invalid JSON, or fails posture validation. `2` if `--output` is a directory or its parent is missing.

---

## fleet scan

Scan every running pod in the target cluster and emit a fleet report. Shells out to `kubectl`, so it uses your kubeconfig/context.

```sh
cepheus fleet scan [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--namespace`, `-n` | all namespaces | Limit scan to one namespace. |
| `--selector`, `-l` | none | Label selector, e.g. `app=api,tier=backend`. |
| `--context` | current context | kubeconfig context to use. |
| `--kubeconfig` | `KUBECONFIG` env or `~/.kube/config` | Path to kubeconfig. |
| `--parallel`, `-j` | `8` | Concurrent analyzer workers (min 1, max 64). |
| `--output`, `-o` | stdout | Write fleet report JSON to this path. |

Output is raw JSON to stdout (parseable via `cepheus fleet scan | jq ...`). With `-o`, a summary line reports pod count, error count, and critical chain count. See [Fleet Operations](Fleet-Operations).

**Exit codes:** `2` on fleet-scan failure (cluster unreachable, kubectl error) or `--output` problems. `0` on success.

---

## fleet diff

Compare two fleet reports and report the posture delta.

```sh
cepheus fleet diff BEFORE AFTER [OPTIONS]
```

`BEFORE` and `AFTER` are fleet-report JSON files from `fleet scan`.

| Option | Default | Description |
|---|---|---|
| `--fail-on-regression` | off | Exit non-zero when any pod regressed (new chains, higher score). |
| `--output`, `-o` | stdout | Write diff JSON to this path. |

**Exit codes:** `1` when `--fail-on-regression` is set and a regression is found. `2` on unreadable/malformed report files or `--output` problems. `0` otherwise.

---

## admission-server

Run as a Kubernetes ValidatingAdmissionWebhook. Listens for AdmissionReview requests on `POST /validate`, converts each PodSpec into a synthetic posture via the analyzer pipeline, evaluates the gates, and returns allow/deny. See [Kubernetes Admission Webhook](Kubernetes-Admission-Webhook).

```sh
cepheus admission-server --cert-file CERT --key-file KEY [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--port` | `8443` | TLS port the webhook listens on. |
| `--cert-file` | required | PEM-encoded TLS certificate (full chain). |
| `--key-file` | required | PEM-encoded private key. |
| `--client-ca` | none | PEM CA bundle. When set, require + verify a client cert (mTLS) so only the kube-apiserver can reach `/validate`. |
| `--bind` | `0.0.0.0` | Bind address. Tighten to a specific interface for stricter isolation. |
| `--health-port` | `8080` | Plaintext-HTTP port for kubelet probes (`/healthz`, `/readyz`). `0` disables it. |
| `--max-severity`, `-m` | none | Deny pods whose analysis produces any chain at this severity or higher. |
| `--baseline`, `-b` | none | Path to a Cepheus report (JSON or SARIF). Pair with `--fail-on-new`. |
| `--fail-on-new` | off | Deny pods that introduce chains absent from `--baseline`. Requires `--baseline`. |
| `--include-kernel-cves` | off | Include kernel-CVE techniques in the gate. Off by default because PodSpec carries no kernel version. Pair with `--node-kernel-lookup`. |
| `--node-kernel-lookup` / `--no-node-kernel-lookup` | off | Resolve cluster Node kernel versions from the K8s API and evaluate each pod against every distinct kernel. Needs `nodes: list` RBAC and `automountServiceAccountToken: true`. Only effective with `--include-kernel-cves`. |
| `--node-kernel-refresh-seconds` | `60.0` | How often the node-kernel cache re-polls the apiserver (floor 5s, ceiling 3600s). |
| `--slack-webhook-url` | env `CEPHEUS_SLACK_WEBHOOK_URL` | Slack incoming-webhook URL. Every DENY (and WARN near-deny) is POSTed. Best-effort, rate-limited, non-blocking. |
| `--pagerduty-routing-key` | env `CEPHEUS_PAGERDUTY_ROUTING_KEY` | PagerDuty Events API v2 routing key. DENY triggers `severity=error`; WARN uses `severity=warning`. |
| `--webhook-url` | env `CEPHEUS_WEBHOOK_URL` | Generic webhook URL. DENY/WARN POSTed as flat JSON. |
| `--fail-open` / `--fail-closed` | `--fail-open` | On internal error, admit (fail-open) or deny (fail-closed) the pod. Default matches Kubernetes' default `failurePolicy`. |

Prefer the env var or a Kubernetes Secret over the notifier flags — flag values are visible in `kubectl describe pod`.

**Exit codes:** does not exit cleanly under normal operation — it blocks until the process is killed. Configuration errors exit `2` at startup: `--fail-on-new` without `--baseline`, an unreadable baseline, missing `--cert-file` / `--key-file` / `--client-ca`, or a failed initial node-kernel fetch when `--node-kernel-lookup --include-kernel-cves` is set. With no gate configured (neither `--max-severity` nor `--fail-on-new`), the server logs results but admits every pod, with a warning.

---

## update

Check whether a newer Cepheus release is available (and optionally apply it).

```sh
cepheus update [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--check` / `--no-check` | `--check` | Check only (default). `--no-check` is an alias for `--apply`. |
| `--apply` | off | When an upgrade is available, run the detected package manager to upgrade in place (with confirmation). |
| `--fail-if-outdated` | off | Exit non-zero when an upgrade is available (useful in CI). |
| `--api-url` | GitHub releases endpoint | Override the releases endpoint (hidden; for testing / mirrors). |

When current, prints an up-to-date message and returns `0`. When an upgrade exists, prints the upgrade paths (pipx, pip, brew, scoop, docker). With `--apply` (or `--no-check`), detects the install method and prompts before running the upgrade command.

**Exit codes:** `2` on update-check failure or upgrade launch failure. The upgrade subprocess's own non-zero return is propagated. `1` when `--fail-if-outdated` is set and an upgrade is available.

---

## notify

Send a one-off notification through the configured channels. Useful for verifying notifier configuration or scripting alerts outside the admission webhook. At least one channel must be configured.

```sh
cepheus notify --namespace NS --pod POD [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--namespace`, `-n` | required | Pod namespace. |
| `--pod`, `-p` | required | Pod name. |
| `--decision` | `DENY` | Event decision: `DENY` or `WARN`. |
| `--reason` | empty | Human-readable reason for the event. |
| `--chain-count` | `0` | Number of escape chains detected (min 0). |
| `--uid` | `manual` | Event UID (used for PagerDuty dedup). |
| `--slack-webhook-url` | env `CEPHEUS_SLACK_WEBHOOK_URL` | Slack incoming-webhook URL. |
| `--pagerduty-routing-key` | env `CEPHEUS_PAGERDUTY_ROUTING_KEY` | PagerDuty Events API v2 key. |
| `--webhook-url` | env `CEPHEUS_WEBHOOK_URL` | Generic JSON webhook URL. |

**Exit codes:** `2` if `--decision` is neither `DENY` nor `WARN`, or if no channel is configured. `1` if a channel reported a delivery error. `0` on best-effort dispatch with no reported problems.

---

## techniques

List all known escape techniques.

```sh
cepheus techniques [OPTIONS]
```

| Option | Default | Description |
|---|---|---|
| `--category`, `-c` | none | Filter by category (matched case-insensitively). |
| `--severity`, `-s` | none | Filter by severity (matched case-insensitively). |
| `--search`, `-q` | none | Search technique name, description, and ID. |

**Exit codes:** `0` always, including when no techniques match the filters (it prints a notice and exits `0`). See the full set at [Technique Catalog](Technique-Catalog).
