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
* 2019.02.13 适配完善后的的 CMake 构建系统。 liuzikai


<br>

# 概述

本文将介绍 macOS 环境下工具链的配置，主要包含以下组件的安装及配置：
* CLion
* ARM-NONE-EABI
* OpenOCD
* 工程配置

其中前三项只需要在本地配置一次即可，而工程配置，由于是和工程绑定，对于每个工程都需要重新配置。

开始之前，请先阅读[工具链配置简介](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE%E9%85%8D%E7%BD%AE%E7%AE%80%E4%BB%8B)和 [CMake 构建系统简介](https://github.com/Meta-Team/Meta-Infantry/wiki/CMake-%E6%9E%84%E5%BB%BA%E7%B3%BB%E7%BB%9F%E7%AE%80%E4%BB%8B)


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

# ARM-NONE-EABI 的安装及配置

ARM-NONE-EABI 可在 ARM 官网下载安装。为了方便起见，这里我们使用 homebrew 安装。注意，此编译工具链并非约新越好，新版本可能会有不兼容的问题。

(Homebrew安装过程省略，如未安装请自行查阅)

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

由于 CLion 的工程配置存在于本地，没有被纳入版本控制，故每次 clone、复制工程都可能需要重新配置。

以下内容适用于 Meta-Infantry - master - 39ec5ca2e870c060b61e903629464a997e8419f0 及之后的版本。

## 使用 CLion 打开工程

建议直接使用 git clone 克隆工程，因为之后需要全部使用 git 管理代码。

由于 CMakeLists.txt 现已支持自动配置编译器，因此即使不在 CLion Preference 中配置工具链也是可以的。但需要注意的是，**默认开发板是 RM Board 2017**，请参考 [CMake 进阶配置](https://github.com/Meta-Team/Meta-Infantry/wiki/CMake-%E8%BF%9B%E9%98%B6%E9%85%8D%E7%BD%AE) 了解如何使用 CMake Profile 选定目标开发板。

## 确认 CMake 配置成功

初次加载工程，CMake 应该会自动进行初始化配置。注意，每个 CMake Profile 都会指出当前 Profile 对应的是哪个开发板。

![](resources/2019-02-13-12-37-21.png)

如果需要重新加载 CMake ，可通过 Tools - CMake - Reset Cache and Reload Project.

![IMAGE](resources/C6CE0C16871FD8B2CA19F83FF39F9337.jpg)

## 尝试编译

选择一个 Target，点击左侧按钮进行编译。初次编译，建议尝试闪灯程序 ut_blink。

![](resources/2019-02-13-12-40-34.png)

编译成功则会有类似如下结果：
![](resources/2019-02-13-12-41-41.png)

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