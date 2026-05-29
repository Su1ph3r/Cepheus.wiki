# Fleet Operations

`cepheus fleet` analyzes every running pod in a cluster in one pass and diffs two snapshots to track posture drift.

`cepheus fleet scan` walks every running pod, runs the analyzer against each pod's PodSpec via the same importer the admission webhook uses, and emits one combined report. `cepheus fleet diff` consumes two reports and emits the delta — which pods gained or lost chains, which changed score.

## How it talks to the cluster

Both commands shell out to `kubectl` rather than embedding a Kubernetes client. The scan runs `kubectl get pods -o json` filtered to `status.phase=Running`, using your current kubeconfig and context unless `--kubeconfig` or `--context` override them. RBAC is identical to any other `kubectl get pods` you run. If `kubectl` is not on `PATH`, the scan fails with a clear error and exit 2.

## `cepheus fleet scan`

```sh
cepheus fleet scan --namespace prod --selector app=api -o fleet-now.json
```

| Flag | Default | Description |
|---|---|---|
| `-n, --namespace` | all namespaces | Limit the scan to one namespace. |
| `-l, --selector` | none | Label selector, e.g. `app=api,tier=backend`. |
| `--context` | current context | kubeconfig context to use. |
| `--kubeconfig` | `KUBECONFIG` or `~/.kube/config` | Path to kubeconfig. |
| `-j, --parallel` | `8` | Concurrent analyzer workers (min 1, max 64). Analysis is CPU-bound; roughly the CPU count is the sweet spot. |
| `-o, --output` | stdout | Write the fleet report JSON to this path. |

With `-o`, the report is written and a summary line reports pod count, error count, and total critical chains. Without `-o`, the JSON goes to stdout via plain `print` so it stays parseable through a pipe (`cepheus fleet scan | jq ...`).

### Per-pod failures do not abort the scan

A single malformed pod — a non-dict `spec`, a partial-deletion record, an analyzer rejection — is captured in that pod's `error` field rather than crashing the run. The report records `pod_count` and `error_count`, and each errored pod keeps its identity so it still appears in a later diff. A scan of a cluster with thousands of pods completes even when some pods are broken. Only a failure that prevents enumeration entirely (kubectl missing, kubeconfig invalid, apiserver unreachable) raises `FleetScanError` and exits 2.

Each pod report carries namespace, name, node, labels, the chain id set, per-severity chain counts, the top chain score, techniques matched, techniques checked, and `error`.

## `cepheus fleet diff`

```sh
cepheus fleet diff fleet-before.json fleet-after.json --fail-on-regression
```

| Argument / flag | Default | Description |
|---|---|---|
| `before` | required | Earlier fleet-report JSON. |
| `after` | required | Later fleet-report JSON. |
| `--fail-on-regression` | off | Exit non-zero when any pod regressed. |
| `-o, --output` | stdout | Write the diff JSON to this path. |

Each pod is classified `added`, `removed`, `regressed`, `improved`, or `unchanged`. A pod is `regressed` when it gains a chain or its top score rises by at least 0.05; `improved` when it loses a chain or its score drops by at least 0.05. The diff output omits `unchanged` rows but counts them in the totals.

### `--fail-on-regression` semantics

`--fail-on-regression` exits 1 only when a pod actually regressed. A regression is a pod present in both snapshots that gained chains or raised its score, OR a brand-new pod that introduced escape chains. A clean new pod — a freshly rolled hardened workload with zero chains — is reported as an addition for visibility but does not trip the gate. Gating on every addition would fail every clean rollout. A removed pod, an improved pod, and a zero-chain addition all leave the exit code at 0.

Malformed report data (unparseable JSON, wrong shape) exits 2, distinct from a clean regression exit 1.

## Track drift over time

```sh
# Nightly: snapshot the cluster.
cepheus fleet scan -o "fleet-$(date +%F).json"

# Compare against yesterday; fail CI if anything regressed.
cepheus fleet diff fleet-2026-05-27.json fleet-2026-05-28.json \
  --fail-on-regression -o drift.json
```

## See also

- [src/cepheus/fleet/scan.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/fleet/scan.py) and [diff.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/fleet/diff.py) — the fleet source.
- [Kubernetes Admission Webhook](Kubernetes-Admission-Webhook) — block risky pods before they schedule.
- [Live Verification](Live-Verification) — confirm a flagged pod's primitives against the running container.
- [CLI Reference](CLI-Reference) — every command and flag.
