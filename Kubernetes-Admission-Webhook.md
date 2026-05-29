# Kubernetes Admission Webhook

`cepheus admission-server` runs as a ValidatingAdmissionWebhook — kube-apiserver hands each pod spec to Cepheus, which converts it to a synthetic posture, runs the analyzer, and returns allow or deny before the pod is scheduled.

On `kubectl apply -f pod.yaml`, the apiserver POSTs an `AdmissionReview` (v1) to the webhook's `/validate` endpoint. Cepheus builds a `ContainerPosture` from the PodSpec, runs the same analyzer pipeline `cepheus analyze` uses, evaluates the configured gates, and returns a verdict. A deny carries a message that kubectl surfaces verbatim to the user.

## What the gate evaluates

The webhook runs the full analyzer but restricts the gate decision to techniques evaluable from a PodSpec alone: capability, mount, runtime, combinatorial, and information-disclosure categories. Kernel CVEs are excluded by default because an AdmissionReview carries no kernel version — including them would false-positive every pod. Enable kernel-CVE gating with `--include-kernel-cves` plus `--node-kernel-lookup` (below).

For the runtime-only check, run [Live Verification](Live-Verification) against the pod after admission.

## Flags

`cepheus admission-server` blocks until killed. Configuration errors exit 2 at startup.

| Flag | Default | Description |
|---|---|---|
| `--port` | `8443` | TLS port the webhook listens on. |
| `--cert-file` | required | PEM TLS certificate (full chain). |
| `--key-file` | required | PEM private key. |
| `--client-ca` | none | PEM CA bundle. When set, require and verify a client cert (mTLS) on the TLS port so only the kube-apiserver can reach `/validate`. Default is server-only TLS. |
| `--bind` | `0.0.0.0` | Bind address. Tighten to one interface for stricter isolation. |
| `--health-port` | `8080` | Plaintext-HTTP port for kubelet probes (`/healthz`, `/readyz`). Set to `0` to disable. |
| `-m, --max-severity` | none | Deny pods whose analysis produces any chain at this severity or higher. |
| `-b, --baseline` | none | Cepheus report (JSON or SARIF). Pair with `--fail-on-new`. |
| `--fail-on-new` | off | Deny pods that introduce chains absent from `--baseline`. Requires `--baseline`. |
| `--include-kernel-cves` | off | Include kernel-CVE techniques in the gate. Needs `--node-kernel-lookup` to source kernel versions. |
| `--node-kernel-lookup` / `--no-node-kernel-lookup` | off | Resolve Node kernel versions via the K8s API and evaluate each pod against every distinct kernel in the cluster. Requires `nodes: list` RBAC and `automountServiceAccountToken: true`. Only effective with `--include-kernel-cves`. |
| `--node-kernel-refresh-seconds` | `60.0` | How often the node-kernel cache re-polls the apiserver. Floor 5s, ceiling 1h. |
| `--slack-webhook-url` | env `CEPHEUS_SLACK_WEBHOOK_URL` | Slack incoming-webhook URL. Every DENY (and WARN-mode near-deny) is POSTed. Best-effort, rate-limited, non-blocking. |
| `--pagerduty-routing-key` | env `CEPHEUS_PAGERDUTY_ROUTING_KEY` | PagerDuty Events API v2 routing key. DENY triggers `severity=error`; WARN uses `severity=warning`. |
| `--webhook-url` | env `CEPHEUS_WEBHOOK_URL` | Generic webhook URL. Every DENY (and WARN-mode near-deny) is POSTed as flat JSON. |
| `--fail-open` / `--fail-closed` | `--fail-open` | On internal error (analyzer crash, malformed input), fail-open admits with a warning; fail-closed denies. Default matches Kubernetes' default `failurePolicy`. |

Prefer the env var or a Kubernetes Secret over the flag for the notifier URLs — flag values are visible in `kubectl describe pod`.

If neither `--max-severity` nor `--fail-on-new` is set, the server logs every decision but admits every pod, with a startup warning.

## Notifier channels

Any combination of the three channels can be enabled. Each DENY and WARN-mode event is dispatched on a daemon thread so the admission decision never blocks on the notifier. DENY and WARN have separate token buckets, so a flood of WARN events cannot starve DENY delivery. Slack and PagerDuty use provider-specific payloads; `--webhook-url` receives a flat JSON shape (`source`, `decision`, `namespace`, `pod`, `reason`, `uid`, `chain_count`). See [src/cepheus/server/notifiers.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/server/notifiers.py).

## Per-pod policy label

Workload authors can request a weaker mode on a single pod via the `cepheus.io/policy` label on `pod.metadata.labels`:

| Value | Effect |
|---|---|
| (absent) | Default. Configured gates apply normally. |
| `enforce` | Same as absent — the explicit form. |
| `warn` | Run analysis; on a would-be deny, admit the pod and surface the gate reason as a kubectl warning. Soft-launch a gate without blocking rollouts. |
| `skip` | Skip analysis entirely; admit with no warnings. The skip is still recorded in the audit log. |

Unknown values fall back to `enforce`, so a typo never silently weakens the gate. The label is on the Pod, not the namespace — for namespace-wide exemptions prefer `namespaceSelector` (below), the standard Kubernetes mechanism.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dind-runner
  labels:
    cepheus.io/policy: skip
spec:
  containers:
    - name: docker
      image: docker:dind
      securityContext:
        privileged: true
```

## Deploying with the Helm chart

The chart at [charts/cepheus-admission/](https://github.com/Su1ph3r/Cepheus/tree/main/charts/cepheus-admission) installs the webhook, provisions TLS, creates the `ValidatingWebhookConfiguration`, and (when node-kernel lookup is on) the RBAC.

Minimal install — cert-manager TLS, all namespaces, block any critical chain:

```sh
helm install cepheus-admission \
  https://github.com/Su1ph3r/Cepheus/raw/main/charts/cepheus-admission \
  --namespace cepheus-system --create-namespace \
  --set gate.maxSeverity=critical
```

### Values groups

`gate` — the gate decision:

```yaml
gate:
  maxSeverity: "critical"   # "" / low / medium / high / critical
  baselinePath: ""          # path to a baseline inside the pod; empty disables
  failOnNew: false          # deny pods that introduce chains vs. baselinePath
  includeKernelCves: false  # gate on kernel CVEs (needs nodeKernelLookup)
```

`tls` — three mutually exclusive modes:

```yaml
# cert-manager (default, recommended) — chart creates a Certificate and
# auto-injects the caBundle into the VWC.
tls:
  certManager:
    enabled: true
    issuerName: ""          # empty = chart creates a self-signed Issuer
    issuerKind: "Issuer"    # or "ClusterIssuer"
    duration: "8760h"
    renewBefore: "720h"

# existingSecret — bring your own. Secret needs tls.crt + tls.key. You
# own rotation and populating the VWC caBundle out-of-band.
tls:
  certManager: { enabled: false }
  existingSecret: "my-webhook-tls"

# selfSigned — one-shot Job at install time. kind/minikube/dev only;
# no rotation, no chain.
tls:
  certManager: { enabled: false }
  selfSigned: true
```

Exactly one of `certManager.enabled` / `existingSecret` / `selfSigned` must be set.

`mtls` — optional client-cert verification on `/validate`:

```yaml
mtls:
  clientCASecret: ""   # Secret with a ca.crt key (the apiserver client-CA)
```

When set, the deployment mounts it and passes `--client-ca` so only the kube-apiserver can reach the webhook.

`nodeKernelLookup` — kernel-CVE gating from Node data:

```yaml
gate:
  includeKernelCves: true
nodeKernelLookup:
  enabled: true        # chart creates ClusterRole (nodes: list) + automounts SA token
  refreshSeconds: 60
```

When `nodeKernelLookup.enabled=true` and `gate.includeKernelCves=false`, the cache refreshes but the gate ignores its data — configure both or neither.

`webhookConfig` — `ValidatingWebhookConfiguration` tuning:

```yaml
webhookConfig:
  failurePolicy: "Ignore"   # "Fail" denies on webhook unreachable; "Ignore" admits
  timeoutSeconds: 10
  namespaceSelector:
    matchExpressions:
      - key: kubernetes.io/metadata.name
        operator: NotIn
        values: ["kube-system"]
```

Opt specific namespaces in instead:

```yaml
webhookConfig:
  namespaceSelector:
    matchLabels:
      cepheus.io/admission: enabled
```

```sh
kubectl label namespace prod cepheus.io/admission=enabled
```

`failOpen` (top-level) controls behavior on internal error, paired with `webhookConfig.failurePolicy`:

```yaml
failOpen: true   # admit with a warnings[] entry; false denies
```

## See also

- [docs/ADMISSION.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/ADMISSION.md) — full deployment guide, cluster-specific notes, troubleshooting.
- [src/cepheus/server/admission.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/server/admission.py) — the handler source.
- [Live Verification](Live-Verification) — the runtime-side check the static gate cannot make.
- [Fleet Operations](Fleet-Operations) — scan pods already running in a cluster.
- [CLI Reference](CLI-Reference) — every command and flag.
