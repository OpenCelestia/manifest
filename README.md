<p align="right"><a href="README.en.md">English</a> | <b>中文</b></p>

# Celestia Manifest

本仓库是 [Celestia](https://github.com/OpenCelestia) 的 **repo manifest**。默认远程是 GitHub `https://github.com/OpenCelestia`，分支 **`main`**。

Gitee 镜像是 [gitee.com/OpenCelestia](https://gitee.com/OpenCelestia)，内容和 GitHub `main` 相同。`default.xml` 仍从 GitHub 拉取。从 Gitee 下载全树用 `gitee.xml`。

## 快速开始

```bash
mkdir -p ~/bin
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
export PATH="${HOME}/bin:${PATH}"

mkdir -p ~/celestia && cd ~/celestia
repo init -u https://github.com/OpenCelestia/manifest.git -b main -m default.xml
repo sync -c -j4

# 从 Gitee 查看文档并下载同一批提交
repo init -u https://gitee.com/OpenCelestia/manifest.git -b main -m gitee.xml
repo sync -c -j4
```

## 子仓库

| 目录 | GitHub 仓库 | 分层 |
|------|-------------|------|
| `application/` | [application](https://github.com/OpenCelestia/application) | 应用层 |
| `docs/` | [docs](https://github.com/OpenCelestia/docs) | 文档 |
| `devstudio/` | [devstudio](https://github.com/OpenCelestia/devstudio) | IDE 工具层（Skill / MCP / CLI） |
| `framework/` | [framework](https://github.com/OpenCelestia/framework) | 框架层 |
| `hardware/` | [hardware](https://github.com/OpenCelestia/hardware) | HAL |
| `project/` | [project](https://github.com/OpenCelestia/project) | 产品工程 |
| `scripts/` | [scripts](https://github.com/OpenCelestia/scripts) | 构建脚本 |
| `system/core/` | [core](https://github.com/OpenCelestia/core) | System Core |
| `third_party/` | [third_party](https://github.com/OpenCelestia/third_party) | 第三方库 |

| 文件 | 分支 | 用途 |
|------|------|------|
| `default.xml` | `main` | `repo init` 默认读取的唯一 manifest |

说明见 [DOWNLOAD.md](./DOWNLOAD.md)。开源边界见 docs 仓库的 `open-source.md`。
