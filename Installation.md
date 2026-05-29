# Installation

Cepheus ships in six forms; pick the one that fits where you run it. Behaviour is identical across all of them — same Python codebase, different distribution.

The CLI binary is `cepheus`. The PyPI distribution is `cepheus-engine` (see [PyPI name note](#pypi-name-cepheus-engine-vs-cepheus)).

| Form | Best for |
|---|---|
| [Container](#container-ghcr) | CI workflows, ephemeral scans without touching the host |
| [Single binary](#single-binary) | Air-gapped hosts, distroless / minimal CI runners, one-file installs |
| [Homebrew](#homebrew-macos--linux) | macOS + Linux workstations |
| [Scoop](#scoop-windows) | Windows workstations |
| [pip](#pip) | Existing Python environments |
| [Source](#from-source) | Contributors, downstream packagers |

## Container (GHCR)

Multi-arch image (`linux/amd64` + `linux/arm64`) published on every release as `ghcr.io/su1ph3r/cepheus`. Tagged `:X.Y.Z`, `:X.Y`, and `:latest`.

```sh
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/su1ph3r/cepheus:latest \
  ci nginx:latest --max-severity critical
```

The docker socket bind-mount lets Cepheus spin up an ephemeral enumeration container. Without it, only posture-file input works. The image runs as non-root user `cepheus` (uid 1000); override with `--user 0:0` if the socket needs host root.

Pin an exact tag in CI (`:0.6.3`); avoid `:latest`.

## Single binary

Self-contained binaries, no Python runtime. Built with Nuitka and published with SHA-256 checksums on the [releases page](https://github.com/Su1ph3r/Cepheus/releases/latest).

```sh
# Linux amd64
curl -L -o cepheus \
  https://github.com/Su1ph3r/Cepheus/releases/latest/download/cepheus-linux-amd64
chmod +x cepheus
./cepheus --version
```

Other artifacts on the same release: `cepheus-linux-arm64`, `cepheus-darwin-arm64`, `cepheus-windows-amd64.exe`, and `SHA256SUMS`. Verify before running:

```sh
curl -L -o SHA256SUMS \
  https://github.com/Su1ph3r/Cepheus/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

## Homebrew (macOS + Linux)

```sh
brew tap su1ph3r/cepheus https://github.com/Su1ph3r/Cepheus
brew install cepheus
cepheus --version
```

The formula downloads the prebuilt binary for your architecture. Upgrade with `brew update && brew upgrade cepheus`.

## Scoop (Windows)

```powershell
scoop install https://raw.githubusercontent.com/Su1ph3r/Cepheus/main/scoop/cepheus.json
cepheus --version
```

For repeatable installs, add the bucket first:

```powershell
scoop bucket add cepheus https://github.com/Su1ph3r/Cepheus
scoop install cepheus/cepheus
```

`scoop update cepheus` fetches the latest release.

## pip

```sh
pip install cepheus-engine
```

Requires Python 3.11 or newer. Pin a version with `pip install cepheus-engine==0.6.3`.

### Optional extras

```sh
pip install 'cepheus-engine[html]'      # HTML report generator (jinja2)
pip install 'cepheus-engine[llm]'       # LLM enrichment via litellm
pip install 'cepheus-engine[html,llm]'  # both
```

- `html` is required for `--format html`. Without it, `analyze --format html` exits 1 with a message to install the extra.
- `llm` is required for `--llm` enrichment. Without it (or without an API key), the report still renders and the missing enrichment is reported as a warning. See [Troubleshooting](Troubleshooting).

### PyPI name: `cepheus-engine` vs `cepheus`

The PyPI distribution is named `cepheus-engine`. The bare `cepheus` name on PyPI is held by an unrelated 2018 project, so `pip install cepheus` does not install this tool. The installed CLI is still `cepheus`, and `import cepheus` still works unchanged.

## From source

```sh
git clone https://github.com/Su1ph3r/Cepheus.git
cd Cepheus
pip install -e '.[dev,html,llm]'
cepheus --version
```

`[dev,html,llm]` pulls the test toolchain plus both runtime extras. See [docs/INSTALL.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/INSTALL.md) for building the same artifacts the release workflow produces.

## Offline / air-gapped install

Download wheels on a connected host, transfer, install with `--no-index`:

```sh
pip download --dest cepheus-offline cepheus-engine
# transfer cepheus-offline/ to the air-gapped host
pip install --no-index --find-links cepheus-offline cepheus-engine
```

Or skip Python: copy the appropriate [single binary](#single-binary). Full offline guidance is in [docs/INSTALL.md](https://github.com/Su1ph3r/Cepheus/blob/main/docs/INSTALL.md).

## Confirm the install

```sh
cepheus --version
```

Prints `cepheus <version>`. The same string comes from `cepheus -V`.

## Next

- [Quick Start](Quick-Start) — capture a posture and read a report.
- [CLI Reference](CLI-Reference) — every command and flag.
