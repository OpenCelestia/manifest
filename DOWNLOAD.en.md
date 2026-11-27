<p align="right"><b>English</b> | <a href="DOWNLOAD.md">中文</a></p>

# Download and build Celestia

Check out [OpenCelestia](https://github.com/OpenCelestia) with **repo + manifest** and build. The default branch is **`main`**. The same commits are mirrored at [Gitee OpenCelestia](https://gitee.com/OpenCelestia), where the docs can be read and the source can be downloaded.

## 1. Requirements

| Item | Requirement |
|------|-------------|
| OS | Linux (Ubuntu 20.04 / 22.04). On Windows, use WSL2 |
| Git | 2.x |
| Python | 3.6+ |
| Toolchain | Nova: `riscv64-anyka-linux-musl-`. Luna: `arm-anycloud-linux-uclibcgnueabi-` |
| Disk | 30 GB or more |

## 2. Install repo and sync

```bash
mkdir -p ~/bin
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
export PATH="${HOME}/bin:${PATH}"

mkdir -p ~/celestia && cd ~/celestia
repo init -u https://github.com/OpenCelestia/manifest.git -b main -m default.xml
repo sync -c -j4
```

To download the same tree from Gitee, use `gitee.xml`. The fetch URL in `default.xml` stays on GitHub. `repo init -m default.xml` against the Gitee manifest still syncs every project from GitHub.

```bash
repo init -u https://gitee.com/OpenCelestia/manifest.git -b main -m gitee.xml
repo sync -c -j4
```

Read the docs on Gitee: [docs/README.md](https://gitee.com/OpenCelestia/docs/blob/main/README.md). Organization: [OpenCelestia](https://gitee.com/OpenCelestia).

The manifest linkfile creates `build.sh` at the workspace root. `AGENTS.md` is written by DevStudio / `./build.sh --product-name …` for the product (see `devstudio/`).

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

## 3. Chip SDK

`system/AnyCloud39AV200/`, `system/AnyCloud39AV100_V2/`, and `system/Sky39AV130/` are not in git. Obtain them from Anyka and unpack:

```text
celestia/system/
├── core/                      ← synced by repo
├── AnyCloud39AV200/V1.04/     ← Nova
├── AnyCloud39AV100_V2/V2.05/  ← Luna production (V2.04 is luna_dev)
└── Sky39AV130/V1.01/          ← Mira (AOS)
```

Vendor `.ko` / `.so` / `.a` files, models, and fonts are not in the repositories either. See `open-source.md` in the docs repository.

## 4. Build

```bash
./build.sh --product-name anypi_nova
./build.sh --product-name anypi_luna
./build.sh -h -f -a --product-name anypi_luna
```

| Flag | Layer |
|------|-------|
| `-t` | third_party |
| `-s` | system/core |
| `-h` | hardware |
| `-f` | framework |
| `-a` | application |
| `-k` | kernel / BSP |
| `-c` | clean |

Output is under `out/<product>/`.

## 5. Clone one repository

```bash
git clone -b main https://github.com/OpenCelestia/<name>.git
git clone -b main https://gitee.com/OpenCelestia/<name>.git
```

On both GitHub and Gitee, the repository name for `system/core` is `core`.
