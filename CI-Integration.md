# CI Integration

`cepheus ci` enumerates a container or image, analyzes the posture, applies severity and regression gates, and exits non-zero when a gate trips — a drop-in step for any build or pull-request pipeline.

## Two call forms

`cepheus ci` takes one positional `TARGET`. It decides what to do with it by checking the filesystem: if `TARGET` is an existing file that parses as a Cepheus posture, it analyzes that file; otherwise it treats `TARGET` as an image reference and enumerates it in an ephemeral container.

Image reference — enumerate, then analyze:

```sh
cepheus ci nginx:latest --max-severity critical --format sarif -o cepheus.sarif
```

This runs `docker run --rm --entrypoint sh IMAGE /tmp/cepheus-enum.sh`, validates the posture JSON, runs the analyzer, and gates the result. Image-based enumeration catches image-level misconfigurations (effective capabilities, default user, declared mounts, kernel CVEs against the CI host kernel). It does not capture runtime-injected posture — ServiceAccount tokens, hostPath mounts declared in a PodSpec, cluster reachability. Distroless and scratch images lack `/bin/sh`; enumerate those from inside a running pod instead.

Pre-captured posture file — analyze only:

```sh
cepheus ci prod-posture.json --baseline baseline.sarif --fail-on-new
```

Use this for a posture captured out-of-band from a running pod (compliance audits, deployed-pod verification). The same enumerator works inside a pod via `kubectl exec`.

## Gates

`cepheus ci` runs no gate by default. With no `--max-severity` and no `--fail-on-new` it renders the report and exits 0. Configure at least one gate to make the step block.

### Severity gate

```sh
cepheus ci my-app:latest --max-severity critical
```

`-m, --max-severity` fails the build if any chain is at the given severity or higher. Values: `low`, `medium`, `high`, `critical`. A flat "never ship a critical-chain container" policy.

### Regression-only gate

```sh
cepheus ci my-app:${GITHUB_SHA} --baseline baseline.sarif --fail-on-new
```

`-b, --baseline` points at a previous Cepheus report (JSON or SARIF). `--fail-on-new` fails the build only when a chain is present in the current scan but absent from the baseline. `--fail-on-new` requires `--baseline`; passing it alone exits 2. Existing chains are accepted; new ones block the merge — the right shape for repos that have not fully hardened yet.

### Both gates

```sh
cepheus ci my-app:${GITHUB_SHA} \
  --max-severity critical \
  --baseline baseline.sarif --fail-on-new \
  --format sarif -o cepheus.sarif
```

Critical chains block immediately; non-critical regressions block relative to the baseline.

## Output

`-f, --format` selects `sarif` (default), `json`, or `text`. `-o, --output` writes the report to a file — recommended in CI. SARIF is the default because GitHub Code Scanning ingests it directly. The report is rendered regardless of gate result, so the artifact exists even when the build fails.

`-r, --runtime` selects `docker` (default) or `podman` for image-based enumeration.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | All gates passed, or no gate configured. |
| 1 | A gate tripped (severity threshold or baseline regression). |
| 2 | Invocation or configuration error (e.g. `--fail-on-new` without `--baseline`). |

## Upload SARIF to GitHub Code Scanning

```yaml
- name: Cepheus CI gate
  run: |
    cepheus ci my-app:${{ github.sha }} \
      --max-severity critical \
      --format sarif --output cepheus.sarif

- name: Upload SARIF to Code Scanning
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: cepheus.sarif
```

Run the upload with `if: always()` so findings reach the Security tab even when the gate step failed. SARIF upload needs `permissions: { security-events: write }` on the job or workflow.

## GitHub Action

`Su1ph3r/cepheus-action` wraps the install and the `cepheus ci` call, then uploads SARIF.

```yaml
name: container security
on: [pull_request]

jobs:
  cepheus:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t my-app:${{ github.sha }} .

      - name: Cepheus scan
        id: cepheus
        uses: Su1ph3r/cepheus-action@v1.0.0
        with:
          image: my-app:${{ github.sha }}
          max-severity: critical
          output: cepheus.sarif
          upload-sarif: "true"

      - name: Gate
        run: |
          echo "passed=${{ steps.cepheus.outputs.passed }}"
          echo "chains=${{ steps.cepheus.outputs.chain-count }}"
```

### Inputs

| Input | Default | Description |
|---|---|---|
| `image` | — | Image reference to scan. Mutually exclusive with `posture-file`. |
| `posture-file` | — | Path to a posture JSON from a previous `cepheus enumerate` run. Mutually exclusive with `image`. |
| `max-severity` | `""` | Fail if any chain is at this severity or higher (`low`/`medium`/`high`/`critical`). Empty disables the severity gate. |
| `baseline` | `""` | Path to a previous report (JSON or SARIF). Required for `fail-on-new`. |
| `fail-on-new` | `"false"` | Fail when a chain appears that is absent from `baseline`. Requires `baseline`. |
| `output` | `"cepheus.sarif"` | SARIF output path. Workspace-relative, no glob characters or `..` segments. |
| `upload-sarif` | `"true"` | Upload the SARIF to Code Scanning. Requires `security-events: write`. |
| `cepheus-version` | `"0.6.3"` | Version installed from PyPI. The PyPI distribution is `cepheus-engine`; the CLI binary stays `cepheus`. |
| `runtime` | `"docker"` | Container runtime for image-based enumeration (`docker` or `podman`). |
| `python-version` | `"3.12"` | Python version Cepheus is installed under. |

Pass exactly one of `image` or `posture-file`. `fail-on-new: "true"` requires `baseline`.

### Outputs

| Output | Description |
|---|---|
| `sarif-path` | Path to the SARIF file the scanner wrote. Reference this rather than `output` directly. |
| `passed` | `true` if all gates passed, `false` if any failed. |
| `chain-count` | Total escape chains detected, as a decimal string. The literal `unknown` is emitted when the SARIF was not produced or could not be parsed — handle `unknown` before any numeric comparison. |
| `sarif-sha256` | Hex SHA-256 of the SARIF as written, captured immediately after the scan. Empty when no SARIF was produced. Use it to detect a later overwrite of the workspace path. |

## See also

- [docs/CI.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/CI.md) — full in-repo CI guide.
- [Output Formats](Output-Formats) — the SARIF and JSON report fields.
- [Kubernetes Admission Webhook](Kubernetes-Admission-Webhook) — gate pods at admission instead of at build time.
- [CLI Reference](CLI-Reference) — every command and flag.
- [Troubleshooting](Troubleshooting) — common CI failures.
