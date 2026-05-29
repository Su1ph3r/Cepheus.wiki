# Live Verification

`cepheus verify` runs the analyzer against a container, then probes each matched technique inside the running container to confirm whether the escape primitive actually works.

Static analysis answers "this posture matches technique X." Verification answers "does X actually work here." For each matched technique that defines a verify command, Cepheus runs the command inside the container and classifies the result. Probes run concurrently by default.

## Usage

```sh
cepheus verify --container-id my-app --all-critical
```

If `--posture` is omitted, `verify` enumerates the container first, then analyzes, then probes.

| Flag | Default | Description |
|---|---|---|
| `-c, --container-id` | required | Running container ID or name to verify against. |
| `-p, --posture` | none | Posture JSON for this container. If omitted, runs `enumerate` against the container first. |
| `--all-critical` | off | Only verify techniques with severity `critical` or `high`. Default verifies all matched techniques. |
| `-t, --technique` | none | Verify only these technique IDs (repeatable). Combines with `--all-critical` via OR. |
| `-r, --runtime` | `docker` | Container runtime for `exec` calls (`docker` or `podman`). |
| `--timeout` | `10` | Per-verifier wall-clock cap in seconds; kills runaway probes. |
| `-j, --parallel` | `0` | Probes to run concurrently. `0` auto-selects `min(8, matched techniques)`; `1` is fully sequential. |
| `-f, --format` | `terminal` | `terminal` (human), `json` (machine), or `sarif` (Code Scanning). |
| `-o, --output` | stdout | Write the verification report to a file. |

## The four outcomes

| Outcome | Meaning |
|---|---|
| `CONFIRMED` | The kernel and runtime permit the primitive. The static match is real. |
| `NOT_CONFIRMED` | The primitive was rejected. The static match was a false positive here. |
| `NO_VERIFIER` | No automated check exists for this technique — it cannot be confirmed or ruled out automatically. |
| `ERROR` | The verifier infrastructure failed: probe timed out, runtime binary missing, exec error. |

In the terminal table each row shows the outcome, severity, technique, and exit code; a summary line gives the per-outcome counts. SARIF maps each outcome to a result `level`: CONFIRMED to error, NO_VERIFIER to warning, NOT_CONFIRMED to note.

## Exit code

`cepheus verify` exits 0 if at least one technique is CONFIRMED, 1 otherwise. This mirrors grep: 0 means "found something" — here, at least one verified escape primitive. For a CI gate where exit 0 should mean "hardened," invert the check in the calling script:

```sh
cepheus verify --container-id my-app --all-critical && exit 1 || echo "no confirmed escape primitives"
```

## Non-destructive probe model

Verify commands are best-effort non-destructive. Most are read-only or use the open-then-close idiom (`exec 3>>X; exec 3>&-`) that triggers the kernel's permission check without actually writing. A couple of probes perform a transient state change that self-cleans on the same shell line — treat those as minimally-destructive transient state rather than strictly read-only. The verifier never exploits the primitive; it confirms only whether the primitive is permitted.

## verify vs analyze

Use `analyze` to model the posture and rank chains from a captured posture file — fast, offline, no container access. Use `verify` when you have a running container and want to separate real primitives from static false positives, or to produce evidence that a flagged escape path is actually reachable. The admission webhook gates on static analysis only; `verify` is the runtime-side check to run against a pod after it is admitted.

## See also

- [CLI Reference](CLI-Reference) — every command and flag.
- [Output Formats](Output-Formats) — the JSON and SARIF report fields.
- [Kubernetes Admission Webhook](Kubernetes-Admission-Webhook) — the static gate `verify` complements.
- [Troubleshooting](Troubleshooting) — common verifier failures.
