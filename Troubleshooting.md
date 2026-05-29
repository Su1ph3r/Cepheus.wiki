# Troubleshooting

Common failures, their cause, and the fix. Error text below is what Cepheus actually prints.

## Enumerator produces no output (distroless / scratch image)

```
Error: enumerator produced no output for image '<image>'. The image likely
lacks /bin/sh (distroless or scratch). Enumerate from inside a running pod
via `cepheus enumerate --container-id <id>` instead.
```

The enumerator is a POSIX shell script. A distroless or scratch image has no `/bin/sh` for it to run in, so `cepheus enumerate --image` (and `cepheus ci <image>`) yields nothing. Cepheus detects the empty output and fails loudly rather than reporting a silent zero-finding scan.

Fix: run the workload as a container/pod and enumerate it live, where a shell from a sidecar or the runtime is reachable:

```sh
cepheus enumerate --container-id <id> -o posture.json
cepheus analyze posture.json
```

The same guard fires for a running container whose `/bin/sh` exits before the enumerator completes:

```
Error: enumerator produced no output for container '<id>'. The container's
/bin/sh likely exited before the enumerator could run, or the enumerator
was killed mid-run.
```

## Container runtime / daemon not reachable

```
Error: '<runtime>' not found in PATH
```

The `docker` (or `podman`) binary is not on PATH. Install it, or pass `--runtime podman` if that is what is installed. If the binary exists but the daemon is unreachable, the enumerator subprocess fails and Cepheus prints the runtime's stderr under `Error running enumerator: ...`. Check the daemon is running and your user can reach the socket. In the container distribution, bind-mount the socket (`-v /var/run/docker.sock:/var/run/docker.sock`); see [Installation](Installation).

The enumerator subprocess is capped at 120s (image-pull time included). On a slow pull or a hung script:

```
Error: enumerator did not complete within 120s ...
```

## Empty or invalid posture JSON rejected

```
Error: <source>: posture is missing required key(s): kernel, runtime. This is
not a valid Cepheus posture; the enumerator likely failed to produce output
(e.g. distroless image, non-POSIX sh, mid-run interruption).
See `cepheus enumerate --help`.
```

A posture must carry top-level `kernel` and `runtime` keys — the analyzer needs both. An empty `{}` or a hand-written fixture missing either is refused before analysis, because the underlying model defaults every field and would otherwise yield a zero-finding scan that passes every gate. Other shape errors:

- `Error: File not found: <path>` — the posture path does not exist.
- `Error: Invalid JSON: ...` — the file is not valid JSON.
- `Error: <source>: posture must be a JSON object (got <type>).` — the top level is not an object.
- `Error: Invalid posture data: ...` — the JSON parsed but failed model validation.

Re-capture the posture with `cepheus enumerate` instead of editing JSON by hand.

## `--output` is a directory or its parent is missing

```
Error: --output is a directory, not a file: <path>
Error: --output parent directory does not exist: <parent>
```

`-o` / `--output` must be a writable file path whose parent directory already exists. Cepheus checks this before writing. Both messages exit `2`. Point `-o` at a file and create the parent directory first.

## A kernel-CVE technique shows low confidence

Kernel-CVE techniques match on a runtime kernel version. When that version is absent or only partly known, Cepheus caps the confidence rather than dropping the technique, so a partial enumeration still produces signal but does not over-claim. The relevant caps:

```
CEPHEUS_KERNEL_ONLY_MAX_CONFIDENCE=0.5    # kernel-version-only matches
CEPHEUS_DISTRO_KERNEL_MAX_CONFIDENCE=0.2  # backport-maintained distro kernels
```

A distro kernel that backports security fixes may show the CVE technique with reduced confidence even when the upstream version string looks vulnerable. This is expected. Tune the caps and other weights via environment variables — see [Scoring & Configuration](Scoring-and-Configuration).

In the admission webhook, kernel-CVE techniques are off by default (`--include-kernel-cves`) because a PodSpec carries no kernel version; pair `--include-kernel-cves` with `--node-kernel-lookup` to source versions from cluster Nodes. See [CLI Reference](CLI-Reference).

## `fleet scan` fails

```
Fleet scan failed: <error>
```

`fleet scan` shells out to `kubectl`, so it needs `kubectl` on PATH and a reachable cluster context. It uses your current kubeconfig/context unless `--kubeconfig` / `--context` override them. Confirm `kubectl get pods` works first, then re-run. The command exits `2` on scan failure. See [Fleet Operations](Fleet-Operations).

## HTML format needs the `html` extra

```
Error: jinja2 is required for HTML reports. Run: pip install 'cepheus-engine[html]'
```

`analyze --format html` needs jinja2, which ships in the `html` extra. Install it:

```sh
pip install 'cepheus-engine[html]'
```

The command exits `1` until the extra is present. See [Installation](Installation).

## `--llm` without the extra or an API key

`--llm` degrades gracefully — the report still renders. Without the extra:

```
Warning: LLM extra not installed. Run: pip install 'cepheus-engine[llm]'
```

With the extra but no key (or a failed call), the analysis warns and continues:

```
Warning: LLM analysis failed: <type>: <message>
```

`--executive-summary` without `--llm` warns and skips the summary:

```
Warning: --executive-summary requires --llm flag
```

Install the extra (`pip install 'cepheus-engine[llm]'`) and set a key to enable enrichment:

```sh
CEPHEUS_LLM_API_KEY=sk-...
CEPHEUS_LLM_MODEL=anthropic/claude-sonnet-4-20250514
```

See [Scoring & Configuration](Scoring-and-Configuration) for the full configuration list.
