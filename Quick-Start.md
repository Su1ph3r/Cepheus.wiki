# Quick Start

Capture a container's posture, analyze it for escape chains, and gate a build — three commands.

This assumes Cepheus is installed (`cepheus --version` works) and a container runtime (`docker` or `podman`) is on PATH. See [Installation](Installation) if not.

## 1. Capture a posture

The enumerator runs inside a container and writes a posture JSON. Enumerate a running container by ID or name:

```sh
cepheus enumerate --container-id mycontainer -o posture.json
```

Or spin up an ephemeral container from an image reference and enumerate that:

```sh
cepheus enumerate --image nginx:1.27-alpine -o posture.json
```

Pass exactly one of `--container-id` or `--image`; passing both or neither exits 2. With `-o` the posture is written to the file; without `-o` it goes to stdout. The default runtime is `docker` — add `--runtime podman` for Podman.

The posture records capabilities, mounts and filesystem types, kernel version, cgroup version, seccomp mode, AppArmor/SELinux profiles, namespace isolation, network and cloud-metadata reachability, socket access, K8s service-account tokens, secret-pattern environment variables, and writable sensitive paths.

## 2. Analyze it

```sh
cepheus analyze posture.json
```

This loads the posture, matches it against the technique database, builds scored attack chains, and prints a terminal table ranked highest-score-first. Each chain shows its severity, the technique(s) it uses, and a composite score.

Narrow to higher-severity findings and change the format as needed:

```sh
cepheus analyze posture.json --min-severity high
cepheus analyze posture.json --format json   -o report.json
cepheus analyze posture.json --format sarif  -o report.sarif
```

`--min-severity` defaults to `low` (show everything). The composite score blends reliability, stealth, and confidence, with a length penalty so a single reliable escape outranks a longer speculative chain. See [Scoring & Configuration](Scoring-and-Configuration).

## 3. Gate a build in one shot

`ci` collapses enumerate + analyze + gate into one command, straight from an image:

```sh
cepheus ci nginx:1.27-alpine --max-severity critical
```

It enumerates the image in an ephemeral container, analyzes the posture, and exits non-zero if any chain is `critical` or higher. Exit codes are stable: `0` pass, `1` gate tripped, `2` usage/IO error — wire those into your pipeline.

The default `ci` output format is SARIF (GitHub Code Scanning ingests it directly). Write it to a file for upload:

```sh
cepheus ci nginx:1.27-alpine --max-severity critical -f sarif -o cepheus.sarif
```

`ci` also accepts a pre-captured posture file in place of the image reference, so step 1's `posture.json` works here too:

```sh
cepheus ci posture.json --max-severity critical
```

## Reading the output

A finding (a chain) carries everything a reviewer needs without re-running the tool: its **severity**, the **affected component(s)** (the container plus the subsystems the chain abuses — capabilities, host mounts, kernel, runtime), the **impact** (what an attacker achieves), and a **recommendation** including the container-runtime flag that closes the primitive. The reliability/stealth/confidence sub-scores and the compliance crosswalk ride along too. Field-by-field detail is in [Output Formats](Output-Formats).

## Where to go next

- [CLI Reference](CLI-Reference) — every command, flag, default, and exit code.
- [Output Formats](Output-Formats) — terminal, JSON, SARIF, MITRE, HTML, and the SARIF property keys.
- [Live Verification](Live-Verification) — confirm matched techniques against a running container with `cepheus verify`.
- [CI Integration](CI-Integration) — the `ci` gate, the GitHub Action, and Code Scanning upload.
