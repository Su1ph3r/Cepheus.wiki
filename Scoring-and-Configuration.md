# Scoring and Configuration

How Cepheus scores escape chains and every `CEPHEUS_*` setting that tunes the pipeline.

## Composite score

[scorer.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/engine/scorer.py) computes one composite score per chain:

```
composite = (reliability × w_r + stealth × w_s + confidence × w_c) × length_penalty
length_penalty = 1.0 / (1.0 + penalty × (chain_length - 1))
```

- `reliability`, `stealth`, `confidence` are the chain's sub-scores (each 0.0–1.0). For a single-technique chain they are the technique's own `reliability`, `stealth`, and the prerequisite-match `confidence`; for a two-step chain they are the arithmetic mean of the two steps.
- `w_r`, `w_s`, `w_c` are the configurable weights (defaults 0.40 / 0.25 / 0.35).
- `penalty` is `chain_length_penalty` (default 0.15). For a single-step chain `chain_length - 1 == 0`, so `length_penalty == 1.0` and there is no penalty. Each additional hop divides the score down, so a single reliable escape outranks a longer speculative one.
- The result is rounded to 4 decimal places.

### Sandbox-runtime discount

After the composite is computed, if the posture reports `runtime.sandbox_runtime` (gVisor, Firecracker, Kata), the score is multiplied by a fixed `0.3` factor in `score_chain()` and re-rounded. This is a hardcoded constant in scorer.py, not a config field — escape likelihood under a sandbox runtime is substantially lower.

`rank_chains()` scores every chain, then sorts by `composite_score` descending.

## How chains are built

[chainer.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/engine/chainer.py) builds chains from the techniques the matcher accepted:

- **Single-technique chains** — `build_single_chains()` wraps each matched technique in a one-step chain. This is the direct-escape path.
- **Combinatorial chains** — techniques in the `COMBINATORIAL` category are already multi-prerequisite; each becomes its own one-step chain labelled `[Combo]`.
- **Two-step chains** — `build_combinatorial_chains()` pairs techniques when `_is_useful_pairing()` returns true. The pairings are an explicit allow-list: info-disclosure → escalation (for example `cloud_metadata_creds` → `k8s_service_account`), LSM-unconfined → capability/CVE escape, and socket → SA-token. Each accepted pair becomes a two-step chain labelled `[Chain] A → B` whose sub-scores are the mean of the two steps and whose severity is the higher of the two.

Chains are at most two hops. The builder runs single-step and natural two-step pairings only — there is no three-step synthesis. The `max_chain_length` filter (`len(c.steps) <= max_chain_length`, default 3) prunes anything longer, so in practice it is a ceiling the two-hop builder never reaches; lower it to 1 to drop all multi-step chains.

## CEPHEUS_* environment variables

All settings come from [config.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/config.py) via pydantic-settings with the `CEPHEUS_` prefix.

| Variable | Default | Meaning |
|---|---|---|
| `CEPHEUS_MIN_CONFIDENCE` | `0.3` | Minimum prerequisite-match confidence for a technique to be reported. |
| `CEPHEUS_MAX_CHAIN_LENGTH` | `3` | Maximum number of steps in a chain; longer chains are pruned. |
| `CEPHEUS_WEIGHT_RELIABILITY` | `0.40` | Scoring weight `w_r` for reliability. |
| `CEPHEUS_WEIGHT_STEALTH` | `0.25` | Scoring weight `w_s` for stealth. |
| `CEPHEUS_WEIGHT_CONFIDENCE` | `0.35` | Scoring weight `w_c` for prerequisite confidence. |
| `CEPHEUS_CHAIN_LENGTH_PENALTY` | `0.15` | Per-step penalty factor in `length_penalty`. |
| `CEPHEUS_KERNEL_ONLY_MAX_CONFIDENCE` | `0.5` | Caps the confidence of techniques whose only prerequisites are kernel-version checks (`kernel_gte` / `kernel_lte` / `kernel_between`). Set to `0.0` to drop them; `1.0` restores the over-confident behaviour. |
| `CEPHEUS_DISTRO_KERNEL_MAX_CONFIDENCE` | `0.2` | Tighter cap for kernels identified as distro/vendor backport builds (WSL2, EKS/AKS/GKE, RHEL, etc.) where the version string alone is unreliable. |
| `CEPHEUS_LLM_MODEL` | `anthropic/claude-sonnet-4-20250514` | LLM model used for optional enrichment. |
| `CEPHEUS_LLM_API_KEY` | `None` | API key for the LLM provider. |
| `CEPHEUS_LLM_BASE_URL` | `None` | Override base URL for the LLM provider. |
| `CEPHEUS_LLM_TEMPERATURE` | `0.3` | Sampling temperature for LLM enrichment. |
| `CEPHEUS_LLM_MAX_TOKENS` | `4096` | Maximum tokens per LLM completion. |
| `CEPHEUS_COLOR` | `True` | Colorized terminal output. |
| `CEPHEUS_VERBOSE` | `False` | Verbose logging. |

### Note on the sandbox factor

The sandbox discount is the hardcoded `0.3` multiplier in scorer.py. There is no `sandbox_mitigation_factor` field in config.py, so it is not tunable via an environment variable in this version. The kernel-only and distro-kernel caps are applied earlier, in the matcher (see [Architecture](Architecture)), before scoring runs.

## Related

- [Architecture](Architecture) — where matching, chaining, and scoring sit in the pipeline.
- [Technique Catalog](Technique-Catalog) — the techniques whose `reliability` and `stealth` feed the score.
