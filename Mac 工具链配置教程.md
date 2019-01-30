本文将介绍 macOS 环境下工具链的配置，主要包含以下组建的安装及配置：
* CLion
* GCC-ARM-NONE-EABI
* OpenOCD
* 工程配置

Versions
* 2018.7.19 Initial Version. liuzikai
* 2018.11.10 Document reframed. liuzikai
* 2019.1.11 Small updates. liuzikai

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
![IMAGE](resources/00A54F02F613328EB6471FD1F6611B3F.jpg =659x417)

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

## 使用 CLion 打开工程

这里以 Insouled\_ChibiOS\_CPP RM_Board 分支为例。但最新工程依然适用（例如 Meta-Infantry）

建议直接使用 git clone 克隆工程，因为之后需要全部使用 git 管理代码。

## 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

* 添加一个 Toolchain 配置，命名为 arm-none-eabi
* 将 C Compiler, C++ Compiler 和 Debugger 更换为 arm-none-eabi
可执行文件一般在 `/usr/local/bin` 目录下，在文件选择窗口，可以按 Cmd+Shift+G 跳转）。

![IMAGE](resources/1600F4795BDF233191F680C56B3D4373.jpg)

File - Setting - Build, Execute, Deployment - CMake

![IMAGE](resources/45A48DE4CEDEA538CBC58B9C2B955534.jpg)

CMake options 中填入的内容为：
`-DCMAKE_EXE_LINKER_FLAGS="--specs=nosys.specs"`

## 确认 CMake 配置成功

![IMAGE](resources/C07C13F77062270DA6DF428546368BEE.jpg =893x287)

如果需要重新加载 CMake ，可通过 Tools - CMake - Reset Cache and Reload Project.

![IMAGE](resources/C6CE0C16871FD8B2CA19F83FF39F9337.jpg =1086x816)

## 尝试编译

选择 `Main | Debug` 进行编译:
![IMAGE](resources/37666F62680083F85284107C1C17F273.jpg =160x29)

编译成功则会有类似如下结果：
![IMAGE](resources/A51A5B472BBEF731E62B5ED93E43662D.jpg =524x281)

## 配置 Run/Debug Configuration

在 `Main | Debug` 的下拉菜单中选择 Edit Configurations.

将 Main 的配置更改为：
![IMAGE](resources/E7167D930C8B68C1CC68857359E4120E.jpg)

Executable 为 config 目录下的 openocd_write.sh。


## 尝试运行

点击运行，如果此时程序没有连接开发版，会有类似这样的提示：

![IMAGE](resources/2AE7AE66C4A871E621112D00D75BE7D0.jpg)

**但不会出现诸如找不到文件之类的错误。**

如果上传成功，会有类似这样的提示：
![IMAGE](resources/D27266B1D09BFAD86E17B713463E4D72.jpg)

另一个target——clean_make则是调用make的clean命令，清理编译产生的文件。