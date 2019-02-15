更新历史
* 2018.11.10 初次发布. liuzikai
* 2018.11.20 修改工程配置部分. liuzikai
* 2019.01.11 细微修改. liuzikai
* 2019.01.30 适配新的 CMake 构建系统。 liuzikai
    * 适用于使用新 CMakeLists.txt 和 ch.make 的工程/分支
    * 需要关注的更改：
        * 配置工具链部分的第二部分，CMake 配置有所修改
        * 工程配置 - 配置 Run/Debug Configuration 有更改。由于 CLion 的工程配置存在于本地，没有被纳入版本控制，故每次克隆、复制工程都可能需要重新配置。
        * 编译时的显示不一样了（变绿喷雾～（不是
* 2019.02.13 适配完善后的的 CMake 构建系统。 liuzikai
* 2019.02.15 增加 ST-Link 驱动安装相关内容

<br>

# 概述

本文将介绍 Windows 环境下工具链的配置，主要包含以下组建的安装及配置：
* CLion
* MinGW
* ARM-NONE-EABI
* OpenOCD
* Git for Windows
* ST-Link 驱动
* 工程配置

其中前5项只需要在本地配置一次即可，而工程配置，由于是和工程绑定，对于每个工程都需要重新配置。

开始之前，请先阅读[工具链配置简介](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE%E9%85%8D%E7%BD%AE%E7%AE%80%E4%BB%8B)和 [CMake 构建系统简介](https://github.com/Meta-Team/Meta-Infantry/wiki/CMake-%E6%9E%84%E5%BB%BA%E7%B3%BB%E7%BB%9F%E7%AE%80%E4%BB%8B)


# CLion 的安装及配置
## 下载CLion for Windows
[CLion: A Cross-Platform IDE for C and C++ by JetBrains](https://www.jetbrains.com/clion/)
## 同时，在JetBrain官网上使用学校邮箱注册一个账号，以获得免费使用期限。
## 安装 CLion
## 初次使用配置：
首次打开，CLion会要求激活，填入使用学校邮箱注册的账号：
![IMAGE](resources/40DFC48C1198083DBC6B2F3BC3CC80A0.jpg)

选择安装插件，请注意，如果对这些插件不了解，请不要随意安装，尤其是第一个Vim插件：
![IMAGE](resources/4AC5C5D8406374FDCC57293A7ECA061B.jpg)

安装完成后，CLion打开：
![IMAGE](resources/2070D7B3244FA530C5341943D51298E0.jpg)

<br>

# MinGW 的安装及配置
[MinGW](http://www.mingw.org)，是 Minimalist GNU for Windows 的缩写，是适用于 Windows 平台的 GNU 工具集。

## 下载并安装 MinGW

[Download File List - MinGW - Minimalist GNU for Windows - OSDN](https://osdn.net/projects/mingw/releases/)

使用 MinGW Installation Manager (mingw-get) 版本
![IMAGE](resources/C7A63D7EDFDA59B0ABCB56817158C98D.jpg)

使用默认选项安装。

## 使用 MinGW Installation Manager 安装必要的工具

MinGW Installation Manager 如图：
![IMAGE](resources/AC37FDF7F0B153EB6D5FCC9170B90F65.jpg)

另外，也可以从开始菜单打开 MinGW Installation Manager
![IMAGE](resources/70EFCB02354EAA1143CF8780D8FD9B81.jpg)

右键选择安装以下的包：

* mingw32-base-bin
* mingw32-gcc-g++-bin
* mingw32-make-bin

（这几个包中包含了许多其他包，不要手动取消）

![IMAGE](resources/E927CEA2A717DA9540E6F092143AE7CD.jpg)

![IMAGE](resources/BF77BA44F5377898A33262E4266F08F4.jpg)

## 应用更改

![IMAGE](resources/11F00B124928C570FB17D1E33BB0A220.jpg)

之后  MinGW Installation Manager 会自动进行下载与安装，这一过程可能耗时较长，建议在网络条件较好的环境下进行，或使用代理。

![IMAGE](resources/698D289E6575E2C7E2128E638792A97E.jpg)

## 配置环境变量

![IMAGE](resources/9D74EC9ACD6A28149D98DB1811CE67DF.jpg)

增加：
* `C:\MinGW\bin`

<br>

# GCC-ARM-NONE-EABI 的安装及配置

## 下载 GCC-ARM-NONE-EABI
[GNU Arm Embedded Toolchain | Downloads – Arm Developer](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

根据操作系统选择对应的版本：

**注意，最新版本工具链可能不稳定！请小心！**

![IMAGE](resources/90E0D15EED45416A4D1B84CCFB597AA4.jpg)


## 安装
## 增加环境变量

找到安装目录，将 bin 文件夹增加到环境变量，我的安装目录：

* `C:\Program Files (x86)\GNU Tools Arm Embedded\7 2018-q2-update\bin`

<br>

# OpenOCD 的安装及配置

OpenOCD 全称是 Open On-Chip Debugger，是一个开源的单片机工具，配合仿真器（adapter）使用，提供烧录程序、 reset 单片机、远程调试等功能。

## 下载 OpenOCD for Windows
[Download OpenOCD for Windows](http://gnutoolchains.com/arm-eabi/openocd/)

![IMAGE](resources/B135975D3814546C9E8A458D9DA1912C.jpg)

## 解压，并将文件夹放置至系统盘某个位置

以下以 `C:\Utilities\OpenOCD-20180728` 为例。

## 设置环境变量

将 bin 文件夹增加到环境变量：

* `C:\Utilities\OpenOCD-20180728\bin`

<br>

# 确认环境变量

到目前为止，环境变量应与下图类似：

![](resources/2019-02-13-13-09-51.png)

**注意环境变量的顺序可能影响编译，如果出现编译出现问题请尝试更改环境变量的顺序。**

<br>

# Git for Windows 的安装及配置

## 下载 Git for Windows
[Git for Windows](https://gitforwindows.org/)

## 安装

# ST-Link 驱动程序安装

下载 ST-Link V2 驱动程序（在 [Meta-Team/Datasheets](https://github.com/Meta-Team/Datasheets) 
中有），根据系统（64位或32位）安装驱动。

# 工程配置

由于 CLion 的工程配置存在于本地，没有被纳入版本控制，故每次 clone、复制工程都可能需要重新配置。

以下内容适用于 Meta-Infantry - master - 6deb98cd02ced7dc9fb00154c057b212b5c833f2 及之后的版本。

## 下载工程

获取工程，推荐使用 git clone 的方式，之后的研发过程也必须使用 git 做版本控制。但在使用之前，需要在本地进行一些配置。在此不作赘述，请自行搜索 git 配置的相关资料。

另外，请将工程目录放置在**没有中文字符、空格**的路径下。

## 使用 CLion 打开工程

由于 CMakeLists.txt 现已支持自动配置编译器，因此只需要使用默认的 MinGW 配置和默认的 CMake Profile 即可。但需要注意的是，**默认开发板是 RM Board 2017**，请参考 [CMake 进阶配置](https://github.com/Meta-Team/Meta-Infantry/wiki/CMake-%E8%BF%9B%E9%98%B6%E9%85%8D%E7%BD%AE)
 了解如何使用 CMake Profile 选定目标开发板。

## 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

添加一个 MinGW 配置，确认以下内容：

![](resources/2019-02-13-13-14-13.png)

## 配置 CMake Profile

File - Setting - Build, Execute, Deployment - CMake

添加一个 CMake Profile，确认有以下内容：

![](resources/2019-02-13-13-16-45.png)

## 确认 CMake 配置成功

![](resources/2019-01-30-14-04-41.png)

如果需要重新加载 CMake ，可通过 Tools - CMake - Reset Cache and Reload Project.

![IMAGE](resources/3860E76344A0F2F6A783C2A216EEEDBC.jpg)

PS: CMake 自动配置时会调用编译器编译一个测试程序，该行为可能被各类杀毒软件判定为危险行为，需要手动放行，如 Windows Defender ：

![IMAGE](resources/BC5625E6E0959A8A789D853A89E8EB00.jpg)

## 尝试编译

选择一个 Target，点击左侧按钮进行编译。初次编译，建议尝试闪灯程序 ut_blink。

![](resources/2019-02-13-13-17-17.png)

编译成功则会有类似如下结果：

![](resources/2019-02-13-13-21-33.png)

## 配置 Run/Debug Configuration

为了快速烧录程序到开发板，我们将 Target 的运行命令设置为调用 OpenOCD。**对于每个 Target 都需要重复以下配置才能实现一键上传程序**

在下拉菜单中选择 Edit Configurations。
![](resources/2019-01-30-14-07-11.png)

将 Main 的配置更改为如下图所示。
* Executable: 手动选择 openocd.exe
* Program arguments: `-f RM_Board_2017.cfg -c "reset_config trst_only combined" -c "program ../build/meta.elf verify reset exit"`
* Working directory: 工程目录下的 config 文件夹的**绝对**路径

![](resources/2019-01-30-14-08-56.png)




## 尝试运行

点击运行，如果此时程序没有连接开发版，会有类似这样的提示：
![IMAGE](resources/E3D446EDFB850DA49B0325A467C9975E.jpg)

**但不会出现诸如找不到文件之类的错误。**

如果上传成功，会有类似这样的提示：
![IMAGE](resources/D27266B1D09BFAD86E17B713463E4D72.jpg)

<br>