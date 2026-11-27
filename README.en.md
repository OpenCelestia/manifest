<p align="right"><b>English</b> | <a href="README.md">中文</a></p>

# Celestia Manifest

Repo manifest for [Celestia](https://github.com/OpenCelestia). The default remote is GitHub `https://github.com/OpenCelestia`, branch **`main`**.

The Gitee mirror is [gitee.com/OpenCelestia](https://gitee.com/OpenCelestia), the same `main` commits. `default.xml` still fetches GitHub. Download the full tree from Gitee with `gitee.xml`.

## Quick start

```bash
mkdir -p ~/bin
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
export PATH="${HOME}/bin:${PATH}"

mkdir -p ~/celestia && cd ~/celestia
repo init -u https://github.com/OpenCelestia/manifest.git -b main -m default.xml
repo sync -c -j4

# Read the docs and download the same commits from Gitee
repo init -u https://gitee.com/OpenCelestia/manifest.git -b main -m gitee.xml
repo sync -c -j4
```

## Repositories

| Path | GitHub repository | Layer |
|------|-------------------|-------|
| `application/` | [application](https://github.com/OpenCelestia/application) | Application |
| `docs/` | [docs](https://github.com/OpenCelestia/docs) | Docs |
| `devstudio/` | [devstudio](https://github.com/OpenCelestia/devstudio) | IDE tools (Skill / MCP / CLI) |
| `framework/` | [framework](https://github.com/OpenCelestia/framework) | Framework |
| `hardware/` | [hardware](https://github.com/OpenCelestia/hardware) | HAL |
| `project/` | [project](https://github.com/OpenCelestia/project) | Product projects |
| `scripts/` | [scripts](https://github.com/OpenCelestia/scripts) | Build scripts |
| `system/core/` | [core](https://github.com/OpenCelestia/core) | System Core |
| `third_party/` | [third_party](https://github.com/OpenCelestia/third_party) | Third-party libraries |

| File | Branch | Role |
|------|--------|------|
| `default.xml` | `main` | The only manifest `repo init` reads by default |

See [DOWNLOAD.en.md](./DOWNLOAD.en.md). Publication limits are in `open-source.md` in the docs repository.
