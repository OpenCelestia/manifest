<p align="right"><a href="DOWNLOAD.en.md">English</a> | <b>中文</b></p>

# Celestia 下载与编译

从 GitHub [OpenCelestia](https://github.com/OpenCelestia) 用 **repo + manifest** 取得源码并编译。默认分支 **`main`**。同一批提交镜像在 [Gitee OpenCelestia](https://gitee.com/OpenCelestia)，可以在 Gitee 上查看文档并下载源码。

## 1. 前置条件

| 项目 | 要求 |
|------|------|
| 操作系统 | Linux（推荐 Ubuntu 20.04 / 22.04）；Windows 建议 WSL2 |
| Git | 2.x |
| Python | 3.6+ |
| 交叉工具链 | Nova：`riscv64-anyka-linux-musl-`；Luna：`arm-anycloud-linux-uclibcgnueabi-` |
| 磁盘 | 建议 ≥ 30 GB |

## 2. 安装 repo 并同步

```bash
mkdir -p ~/bin
curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
export PATH="${HOME}/bin:${PATH}"

mkdir -p ~/celestia && cd ~/celestia
repo init -u https://github.com/OpenCelestia/manifest.git -b main -m default.xml
repo sync -c -j4
```

从 Gitee 下载同一棵树时用 `gitee.xml`。`default.xml` 的 fetch 仍是 GitHub；如果对 Gitee 上的 manifest 执行 `repo init -m default.xml`，`repo sync` 还是会去 GitHub 拉代码。

```bash
repo init -u https://gitee.com/OpenCelestia/manifest.git -b main -m gitee.xml
repo sync -c -j4
```

文档在 Gitee 上直接打开：[docs/README.md](https://gitee.com/OpenCelestia/docs/blob/main/README.md)。仓库页：[OpenCelestia](https://gitee.com/OpenCelestia)。

同步完成后，manifest 的 linkfile 会在根目录生成 `build.sh`。`AGENTS.md` 由 DevStudio / `./build.sh --product-name …` 按产品写入（见 `devstudio/`）。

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

## 3. 芯片 SDK

`system/AnyCloud39AV200/`、`system/AnyCloud39AV100_V2/`、`system/Sky39AV130/` 不在 Git 中，向安凯微取得后解压：

```text
celestia/system/
├── core/                      ← repo 已同步
├── AnyCloud39AV200/V1.04/     ← Nova
├── AnyCloud39AV100_V2/V2.05/  ← Luna 量产（V2.04 为 luna_dev）
└── Sky39AV130/V1.01/          ← Mira（AOS）
```

厂商 `.ko` / `.so` / `.a`、模型和字库也不在仓库里。见 docs 仓库的 `open-source.md`。

## 4. 编译

```bash
./build.sh --product-name anypi_nova
./build.sh --product-name anypi_luna
./build.sh -h -f -a --product-name anypi_luna
```

| 参数 | 说明 |
|------|------|
| `-t` | third_party |
| `-s` | system/core |
| `-h` | hardware |
| `-f` | framework |
| `-a` | application |
| `-k` | kernel / BSP |
| `-c` | clean |

产物在 `out/<product>/`。

## 5. 单仓克隆

```bash
git clone -b main https://github.com/OpenCelestia/<name>.git
git clone -b main https://gitee.com/OpenCelestia/<name>.git
```

`system/core` 在 GitHub 和 Gitee 上的仓库名都是 `core`。
