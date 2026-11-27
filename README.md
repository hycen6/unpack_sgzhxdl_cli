# 三幻 Spine 动态立绘还原工具

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

本项目是 [unpack_sgzhxdl](https://github.com/hycen6/unpack_sgzhxdl) 的 Rust 命令行版本，用于整理《三国志幻想大陆》的美术资源，并查找还原 Spine 动态立绘所需的贴图、图集和骨骼文件。

使用前，请按[美术资源提取指南](./AboutArtsResource.md)将 `miniRes` 或 `udp` 导出到电脑。工具会重命名或移动工作目录中的文件，建议对解压后的副本操作，并保留原始压缩包。

## 安装与启动

### 下载预编译文件

从 [GitHub Releases](https://github.com/hycen6/unpack_sgzhxdl_cli/releases) 下载对应系统和架构的文件。

| 系统 | 架构 | 文件名 |
| --- | --- | --- |
| Windows | x86-64 | `unpack_sgzhxdl_cli-windows-x86_64.exe` |
| macOS | Apple 芯片（ARM64） | `unpack_sgzhxdl_cli-macos-aarch64` |
| macOS | Intel（x86-64） | `unpack_sgzhxdl_cli-macos-x86_64` |
| Linux | x86-64 | `unpack_sgzhxdl_cli-linux-x86_64` |
| Linux | ARM64 | `unpack_sgzhxdl_cli-linux-aarch64` |

在下载目录打开终端。Windows 可在 PowerShell 中运行以下命令。

```powershell
.\unpack_sgzhxdl_cli-windows-x86_64.exe
```

macOS 和 Linux 需要先添加执行权限。以下以 Apple 芯片版 macOS 为例，其他平台请换成表中的文件名。

```bash
chmod +x unpack_sgzhxdl_cli-macos-aarch64
./unpack_sgzhxdl_cli-macos-aarch64
```

### 从源码编译

通过 [rustup](https://rustup.rs/) 安装稳定版 Rust，然后执行以下命令。

```bash
git clone https://github.com/hycen6/unpack_sgzhxdl_cli.git
cd unpack_sgzhxdl_cli
cargo build --release
```

macOS 和 Linux 的可执行文件位于 `target/release/unpack_sgzhxdl_cli`，Windows 则运行 `target\release\unpack_sgzhxdl_cli.exe`。

### 指定工作目录

直接启动时，可从当前目录的一级子目录中选择，或手动输入路径。启动时也可用 `--work-dir`（简写 `-w`）指定资源目录。路径包含空格时请加引号。

```bash
./target/release/unpack_sgzhxdl_cli --work-dir "./miniRes"
./target/release/unpack_sgzhxdl_cli --help
```

如果下载的是预编译文件，将示例中的可执行文件路径换成前面对应平台的启动命令即可。

## 处理资源

在交互菜单中用方向键选择操作，按回车确认。依次执行以下三项，每项完成后会返回菜单。

1. **恢复文件扩展名**。识别无扩展名的 PNG、JSON、XML、Atlas 和 Skel 文件，并补上对应的扩展名。
2. **归类文件**。将 `.atlas` 和 `.skel` 文件分别移动到工作目录上一级的 `atlas/` 和 `skels/` 中。
3. **重命名 PNG 文件（按尺寸）**。按 `size_宽度x高度.png` 命名，例如 `size_2017x1937.png`。遇到重名时，工具会添加数字后缀。

## 还原 Spine 动态立绘

1. **定位贴图**。在处理后的 PNG 中找到包含目标角色部件的贴图，记录尺寸，并将贴图复制到单独的目录，例如 `三幻立绘/SP孙策/`。
2. **查找图集**。选择「搜索 Atlas 内容」，输入宽和高，例如 `2017,1937`。同尺寸可能对应多个图集，可结合贴图中的部件与 Atlas 条目进一步确认。将匹配的 `.atlas` 文件复制到立绘目录。
3. **查找骨骼文件**。从 Atlas 中选取有辨识度的部件名，在「搜索 Skel 内容」中输入，多个关键词用空格分隔，例如 `jianjia_shengzi_l_01 jianjia_shengzi_l_02 jiao_r`。工具会返回包含全部关键词的文件。确认后将对应的 `.skel` 文件复制到立绘目录。
4. **匹配贴图文件名**。按 Atlas 中列出的文件名重命名 PNG。如果图集中有多张贴图，请逐张核对尺寸和文件名。
5. **导入查看器**。将配套的 PNG、Atlas 和 Skel 文件导入支持对应 Spine 版本的软件，例如 Live2DViewerEx。

例如，以下 Atlas 片段对应两张贴图，应将尺寸为 `2017 × 1937` 的 PNG 命名为 `skeleton.png`，将尺寸为 `300 × 169` 的 PNG 命名为 `skeleton1.png`。

```text
skeleton.png
size: 2017,1937

skeleton1.png
size: 300,169
```
