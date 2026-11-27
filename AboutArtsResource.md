# 三幻美术资源提取指南

本指南以 Android 版《三国志幻想大陆》为例，演示如何通过 MuMu 模拟器和 MT 管理器，将还原 Spine 动态立绘所需的资源导出到电脑。已获取 Root 权限的 Android 手机，也可直接使用 MT 管理器提取。

## 确认资源目录

游戏资源位于 `/data/data/<实际包名>/files/` 下。以九游版为例，包名为 `com.aligames.star.sgzhxdl.aligames`。其他渠道的包名可能不同，请在 MT 管理器中确认实际包名。

| 目录 | 内容 |
| --- | --- |
| `miniRes/` | 安装包随附的基础美术资源 |
| `udp/` | 游戏增量更新下载的资源，例如新增武将和皮肤 |

资源目录下也可能包含 `cri_res/`，其中有 `.usm` 视频及 `.acb`、`.awb` 音频。这些文件需要用专门的工具处理。

![美术资源目录示例](./static/arts_dir.png)

## 1. 准备提取环境

### 使用 MuMu 模拟器

1. 从 [MuMu 模拟器官网](https://mumu.163.com/) 下载并安装对应平台的版本。
2. 在 MuMu 中启动或创建一个 Android 实例，然后在该实例的设置中开启 **Root 权限**。Windows 和 macOS 的设置入口随版本而异，请以当前界面为准。修改后如有提示，重启该实例。
3. 在同一个实例中安装三幻和 [MT 管理器](https://mt2.cn/)。
4. 启动三幻并等待资源下载完成。要提取更新资源时，请先确认游戏已下载所需内容。

### 使用已 Root 的 Android 手机

在安装了三幻的手机上安装 [MT 管理器](https://mt2.cn/)，并在游戏内下载所需资源。

## 2. 将资源打包

1. 打开 MT 管理器，在授权弹窗中允许获取 Root 权限。
2. 打开 `/data/data/<实际包名>/files/`，找到 `miniRes` 或 `udp`。如果看不到包名目录，先检查 MT 管理器是否已获得 Root 权限。
3. 以 `miniRes` 为例，长按目录并选择「压缩」，将格式选为 ZIP，压缩级别选为「仅存储」。这样可以把大量小文件打成一个包，减少压缩耗时，也便于传输。提取 `udp` 时重复同样的操作即可。

![在 MT 管理器中定位资源目录](./static/compress_dir.png)
![选择压缩操作](./static/compress_step1.png)
![设置压缩级别](./static/compress_step2.png)

## 3. 将压缩包传到电脑

### Windows 上的 MuMu 模拟器

1. 在模拟器右上角打开「主菜单」→「更多工具」→「共享文件夹」，查看 Android 端和电脑端的共享目录。
2. 用 MT 管理器将压缩包复制到 Android 端的共享目录。部分版本显示为 `/storage/emulated/0/$MuMu12Shared`，请以当前实例显示的路径为准。
3. 在共享文件夹面板中选择打开电脑端共享目录，从文件资源管理器中取出压缩包。

参见 [MuMu 官方文件互传教程（Windows）](https://www.mumuplayer.com/help/win/file-transfer-guide.html)。

### macOS 上的 MuMu 模拟器

1. 在 macOS 菜单栏打开 MuMu 的「工具」菜单，找到在 Android 设备中打开共享文件夹的选项。
2. 在 MT 管理器中将压缩包复制到该共享目录。
3. 回到「工具」菜单，选择在访达中打开共享文件夹，即可找到压缩包。

![在 macOS 中定位 MuMu 共享文件夹](./static/mac_shared_dir2.png)
![在访达中查看共享文件夹](./static/mac_shared_dir3.png)

参见 [MuMu 官方文件互传教程（macOS）](https://www.mumuplayer.com/help/mac/transfer-files.html)。

### Android 手机

用 MT 管理器将压缩包复制到手机内部存储的 `Download/` 等可访问目录，再通过 USB 数据线或其他文件传输方式复制到电脑。

## 4. 解压并选择工作目录

1. 在电脑上解压 `miniRes.zip` 或 `udp.zip`，确认得到包含资源文件的 `miniRes/` 或 `udp/`。
2. 若解压目录中有 `cri_res/`，可将它移出工作目录，减少后续扫描的文件量。
3. 启动工具，选择解压得到的资源目录，按 README 中的[资源处理步骤](./README.md#处理资源)继续操作。

![解压后的资源目录](./static/unziped.png)
