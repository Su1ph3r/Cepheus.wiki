# Architecture

Cepheus is a two-stage pipeline: a POSIX shell enumerator captures a container's posture, and a Python analysis engine turns that posture into scored escape chains.

Full internals: [docs/ARCHITECTURE.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/ARCHITECTURE.md).

## Two stages

### 1. Enumerator (`cepheus-enum.sh`)

A POSIX shell script with zero external dependencies that runs inside the target container and dumps its security posture to JSON. It works under busybox sh (Alpine), dash/bash (Ubuntu/Debian), and can be copied into distroless or scratch containers. It reads, among other sources:

- `/proc/self/status` — capabilities (hex decode) and seccomp mode
- `/proc/mounts` and `/proc/self/mountinfo` — mounts and filesystem types
- `uname -r` — kernel version
- `/sys/fs/cgroup/` — cgroup v1/v2 detection
- `/proc/self/attr/current` — AppArmor / SELinux
- `/proc/1/ns/*` versus `/proc/self/ns/*` — namespace isolation
- network probes — cloud metadata (`169.254.169.254`) and Docker / containerd / CRI-O socket reachability
- Kubernetes — service-account token, RBAC, pod security standard, node-access indicators
- runtime versions — Docker, containerd, CRI-O, runc
- environment variables — secret detection by name only, never values
- GPU — NVIDIA devices and toolkit/driver versions
- sandbox runtime — gVisor, Firecracker, Kata

The enumerator never analyzes; it only observes. Separating capture from analysis lets you collect posture in a locked-down container and analyze it elsewhere.

### 2. Analysis engine (`cepheus` CLI)

The Python engine ingests the posture JSON and runs a deterministic pipeline:

1. **Technique loading** — `technique_db.py` provides the 65 `EscapeTechnique` objects with declarative `Prerequisite` checks.
2. **Prerequisite matching** — `matcher.py` resolves each prerequisite's dot-path into the posture model and applies a typed check (`contains`, `any_of`, `equals`, `not_equals`, `gte`/`lte`, `kernel_gte`/`kernel_lte`/`kernel_between`, `exists`, `not_empty`, `regex`, `version_lte`). A missing field uses the prerequisite's `confidence_if_absent` rather than failing outright, so a partial enumeration still produces signal. Techniques whose prerequisites are exclusively kernel-version checks are capped at `kernel_only_max_confidence`; kernels recognized as distro/vendor backport builds get the tighter `distro_kernel_max_confidence` cap.
3. **Chain building** — `chainer.py` builds single-technique chains, wraps combinatorial techniques, and synthesizes natural two-step pairings (info-disclosure → escalation, and other allow-listed pairs). See [Scoring and Configuration](Scoring-and-Configuration).
4. **Scoring** — `scorer.py` computes the weighted composite, applies the chain-length penalty, and discounts sandbox runtimes.
5. **Remediation** — the analyzer collects per-technique remediation guidance and runtime flags, sorted by severity.
6. **Output** — results render to terminal tables, JSON, SARIF 2.1.0, a self-contained HTML report, or a MITRE ATT&CK Navigator layer.
7. **Executive summary (optional)** — `--executive-summary` with `--llm` produces an LLM-generated summary.
8. **Diff** — `differ.py` compares two posture analyses to show remediated, new, and changed risks.

## Module layout

Engine code lives under `src/cepheus/`:

- **`enumerator/cepheus-enum.sh`** — the POSIX shell enumerator, bundled in the wheel.
- **`models/`** — `posture.py` (`ContainerPosture` and sub-models), `technique.py` (`EscapeTechnique` + the `Prerequisite` DSL), `chain.py` (`EscapeChain` / `ChainStep`), `result.py` (`AnalysisResult`).
- **`engine/`** — `technique_db.py` (the 65 techniques), `poc_templates.py`, `matcher.py`, `chainer.py`, `scorer.py`, `differ.py`, `verifier`-backed live probes, and `analyzer.py` (the orchestrator).
- **`importers`** — posture ingestion from a captured JSON file or a scanned image.
- **`output/`** — `terminal.py`, `json_report.py`, `html_report.py` (Jinja2), `sarif.py`, `mitre_layer.py`, `diff_terminal.py`.
- **`server`** — the Kubernetes admission webhook (`admission-server`). See [Threat Model](Threat-Model).
- **`fleet`** — the cluster fleet scanner (`fleet scan` / `fleet diff`), which shells out to `kubectl`.
- **`llm/`** — `client.py` (a LiteLLM wrapper) and `prompts.py` for optional enrichment.

## Data flow

```
Target container                         Attack box / host
┌────────────────────┐                   ┌────────────────────────────────┐
│ cepheus-enum.sh    │ ── posture.json ─→│ cepheus analyze posture.json    │
│ capabilities,      │                   │   matcher → chainer → scorer    │
│ mounts, kernel,    │                   │   → analyzer → output           │
│ cgroups, seccomp,  │                   │   (terminal / JSON / SARIF /    │
│ LSM, namespaces,   │                   │    HTML / MITRE) + optional LLM │
│ network, creds…    │                   │                                 │
└────────────────────┘                   └────────────────────────────────┘
```

## Related

- [Scoring and Configuration](Scoring-and-Configuration) — the scoring formula and every `CEPHEUS_*` setting.
- [Technique Catalog](Technique-Catalog) — the 65 techniques the matcher evaluates.
- [Threat Model](Threat-Model) — trust boundaries across the CLI, web viewer, fleet scanner, and admission webhook.
