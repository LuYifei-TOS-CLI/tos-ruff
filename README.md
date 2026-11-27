# ruff for TerraMaster TOS

在终端使用 ruff 检查和格式化 Python 源文件。上游开发者为 Charles Marsh and the Ruff contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-ruff/releases)

在 Python 项目目录执行静态检查，并检查代码是否符合格式要求。以下两条命令会输出结果，保留现有源文件。

```sh
ruff check .
ruff format --check .
```

## 隐私与来源

示例在 TNAS 上静态分析本地 Python 文件。去掉格式检查的 `--check` 或使用 `ruff check --fix` 会修改源文件。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/astral-sh/ruff) · [对应版本源码](https://github.com/astral-sh/ruff/tree/0.17.4) · [上游使用手册](https://docs.astral.sh/ruff/)
