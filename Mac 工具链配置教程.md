本文将介绍 macOS 环境下工具链的配置，主要包含以下组建的安装及配置：
* CLion
* GCC-ARM-NONE-EABI
* OpenOCD
* 工程配置

更新历史

* 2018.07.19 初次发布。 liuzikai
* 2018.11.10 文档结构重构。 liuzikai
* 2019.01.11 一些小的修改。 liuzikai
* 2019.01.30 适配新的 CMake 构建系统。 liuzikai
    * 适用于使用新 CMakeLists.txt 和 ch.make 的工程/分支
    * 需要关注的更改：
        * 配置工具链部分的第二部分，CMake 配置有所修改
        * 工程配置 - 配置 Run/Debug Configuration 有更改。由于 CLion 的工程配置存在于本地，没有被纳入版本控制，故每次克隆、复制工程都可能需要重新配置。
        * 编译时的显示不一样了（变绿喷雾～（不是


<br>

# CLion 的安装及配置
## 下载CLion for Mac
[CLion: A Cross-Platform IDE for C and C++ by JetBrains](https://www.jetbrains.com/clion/)
## 同时，在JetBrain官网上使用学校邮箱注册一个账号，以获得免费使用期限。
## 安装 CLion
## 初次使用配置

首次打开，CLion 会要求激活，填入使用学校邮箱注册的账号。

CLion 会推荐插件，请注意，如果对这些插件不了解，请不要随意安装，尤其是第一个Vim插件

安装完成后，CLion打开：
![IMAGE](resources/00A54F02F613328EB6471FD1F6611B3F.jpg)

<br>

# GCC-ARM-NONE-EABI 的安装及配置

GCC-ARM-NONE-EABI 可在 ARM 官网下载安装。为了方便起见，这里我们使用 homebrew 安装（尽管可能不是官方最新版）。

(Homebrew安装过程省略)

在终端中执行以下命令：

```bash
brew install px4/px4/gcc-arm-none-eabi
```
<br>

# OpenOCD 的安装及配置

OpenOCD 全称是 Open On-Chip Debugger，是一个开源的单片机工具，配合仿真器（adapter）使用，提供烧录程序、 reset 单片机、远程调试等功能。


这里我们依然使用 homebrew 安装。

在终端中执行以下命令：

```bash
brew install openocd
```

<br>

# 工程配置

由于 CLion 的工程配置存在于本地，没有被纳入版本控制，故每次克隆、复制工程都可能需要重新配置。

## 使用 CLion 打开工程

这里以 Meta-Infantry - master - 15b159600b0fb4c3d16e8980b68161d132ce13c3 为例。

建议直接使用 git clone 克隆工程，因为之后需要全部使用 git 管理代码。

## 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

* 添加一个 Toolchain 配置，命名为 arm-none-eabi
* 将 C Compiler, C++ Compiler 和 Debugger 更换为 arm-none-eabi
可执行文件一般在 `/usr/local/bin` 目录下，在文件选择窗口，可以按 Cmd+Shift+G 跳转）。

![IMAGE](resources/1600F4795BDF233191F680C56B3D4373.jpg)

File - Setting - Build, Execute, Deployment - CMake

* 添加配置 ARM-Debug，填入如下内容。CMake options 中填入的内容为：
`-DCMAKE_EXE_LINKER_FLAGS="--specs=nosys.specs"`
![](resources/2019-01-30-13-34-37.png)

## 确认 CMake 配置成功

![](resources/2019-01-30-13-37-55.png)

如果需要重新加载 CMake ，可通过 Tools - CMake - Reset Cache and Reload Project.

![IMAGE](resources/C6CE0C16871FD8B2CA19F83FF39F9337.jpg)

## 尝试编译

选择一个 Target，点击左侧按钮进行编译:
![](resources/2019-01-30-13-39-09.png)

编译成功则会有类似如下结果：
![](resources/2019-01-30-13-41-32.png)

## 配置 Run/Debug Configuration

为了快速烧录程序到开发板，我们将 Target 的运行命令设置为调用 OpenOCD。**对于每个 Target 都需要重复以下配置才能实现一键上传程序**

在下拉菜单中选择 Edit Configurations。
![](resources/2019-01-30-13-44-26.png)

将要修改的 Target 的配置更改为如下图所示。Executable 为 config 目录下的 openocd_write.sh。

![](resources/2019-01-30-13-46-05.png)


## 尝试运行

点击运行，如果此时程序没有连接开发版，会有类似这样的提示：

![IMAGE](resources/2AE7AE66C4A871E621112D00D75BE7D0.jpg)

**但不会出现诸如找不到文件之类的错误。**

如果上传成功，会有类似这样的提示：
![IMAGE](resources/D27266B1D09BFAD86E17B713463E4D72.jpg)