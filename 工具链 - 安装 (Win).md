工具链 - 安装（Win）

本文将介绍 Windows 环境下工具链的配置，主要包含以下组建的安装及配置：
* CLion
* MinGW
* ARM-NONE-EABI
* OpenOCD
* Git for Windows
* ST-Link 驱动

前置阅读资料：[工具链 - 简介](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE---%E7%AE%80%E4%BB%8B) 

请注意，工具时常更新，本文不一定及时更新。安装遇到问题时，建议仔细阅读提示，配合 Google 尝试理解问题原因，并顺便**更新本文档**（文档编辑方法参见 [Wiki Home](https://github.com/Meta-Team/Meta-Infantry/wiki)），你的贡献能为后续的人提供帮助！

- [CLion 的安装及配置](#clion-的安装及配置)
- [MinGW 的安装及配置](#mingw-的安装及配置)
  - [下载并安装 MinGW](#下载并安装-mingw)
  - [使用 MinGW Installation Manager 安装必要的工具](#使用-mingw-installation-manager-安装必要的工具)
  - [应用更改](#应用更改)
  - [配置环境变量](#配置环境变量)
- [GCC-ARM-NONE-EABI 的安装及配置](#gcc-arm-none-eabi-的安装及配置)
  - [下载并安装 GCC-ARM-NONE-EABI](#下载并安装-gcc-arm-none-eabi)
  - [增加环境变量](#增加环境变量)
- [OpenOCD 的安装及配置](#openocd-的安装及配置)
  - [下载 OpenOCD for Windows](#下载-openocd-for-windows)
  - [解压，并将文件夹放置至系统盘某个位置](#解压并将文件夹放置至系统盘某个位置)
  - [设置环境变量](#设置环境变量)
- [确认环境变量](#确认环境变量)
- [Git for Windows 的安装及配置](#git-for-windows-的安装及配置)
- [ST-Link 驱动程序安装](#st-link-驱动程序安装)
- [下一步](#下一步)
- [更新历史](#更新历史)

## CLion 的安装及配置
下载 CLion for Mac：[CLion: A Cross-Platform IDE for C and C++ by JetBrains](https://www.jetbrains.com/clion/)

同时，在 JetBrain 官网上使用学校邮箱注册一个账号，以获得免费使用期限。建议使用 ZJU 邮箱。

下载完成后，安装 CLion。首次打开，CLion会要求激活，填入使用学校邮箱注册的账号：
![IMAGE](resources/40DFC48C1198083DBC6B2F3BC3CC80A0.jpg)

选择安装插件，请注意，如果对这些插件不了解，请不要随意安装，尤其是第一个 Vim 插件：
![IMAGE](resources/4AC5C5D8406374FDCC57293A7ECA061B.jpg)

安装完成后，CLion打开，请确保使用 2019.1 或以后的版本：

![](resources/2019-08-21-22-57-39.png)

## MinGW 的安装及配置
[MinGW](http://www.mingw.org)，是 Minimalist GNU for Windows 的缩写，是适用于 Windows 平台的 GNU 工具集。

### 下载并安装 MinGW

[Download File List - MinGW - Minimalist GNU for Windows - OSDN](https://osdn.net/projects/mingw/releases/)

使用 MinGW Installation Manager (mingw-get) 版本
![IMAGE](resources/C7A63D7EDFDA59B0ABCB56817158C98D.jpg)

使用默认选项安装。

### 使用 MinGW Installation Manager 安装必要的工具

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

### 应用更改

![IMAGE](resources/11F00B124928C570FB17D1E33BB0A220.jpg)

之后  MinGW Installation Manager 会自动进行下载与安装，这一过程可能耗时较长，建议在网络条件较好的环境下进行，或使用代理。

![IMAGE](resources/698D289E6575E2C7E2128E638792A97E.jpg)

### 配置环境变量

![IMAGE](resources/9D74EC9ACD6A28149D98DB1811CE67DF.jpg)

增加：
* `C:\MinGW\bin`

## GCC-ARM-NONE-EABI 的安装及配置

### 下载并安装 GCC-ARM-NONE-EABI
[GNU Arm Embedded Toolchain | Downloads – Arm Developer](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

根据操作系统选择对应的版本：

**注意，最新版本工具链可能不稳定！请小心！**

![IMAGE](resources/90E0D15EED45416A4D1B84CCFB597AA4.jpg)

下载完成后，进行安装

### 增加环境变量

找到安装目录，将 bin 文件夹增加到环境变量，我的安装目录：

* `C:\Program Files (x86)\GNU Tools Arm Embedded\7 2018-q2-update\bin`

## OpenOCD 的安装及配置

OpenOCD 全称是 Open On-Chip Debugger，是一个开源的单片机工具，配合仿真器（adapter）使用，提供烧录程序、 reset 单片机、远程调试等功能。

### 下载 OpenOCD for Windows
[Download OpenOCD for Windows](http://gnutoolchains.com/arm-eabi/openocd/)

![IMAGE](resources/B135975D3814546C9E8A458D9DA1912C.jpg)

### 解压，并将文件夹放置至系统盘某个位置

以下以 `C:\Utilities\OpenOCD-20180728` 为例。

### 设置环境变量

将 bin 文件夹增加到环境变量：

* `C:\Utilities\OpenOCD-20180728\bin`

## 确认环境变量

到目前为止，环境变量应与下图类似：

![](resources/2019-02-13-13-09-51.png)

**注意环境变量的顺序可能影响编译，如果出现编译出现问题请尝试更改环境变量的顺序。**

## Git for Windows 的安装及配置

下载 Git for Windows：[Git for Windows](https://gitforwindows.org/)，并安装。

## ST-Link 驱动程序安装

下载 ST-Link V2 驱动程序（在 [Meta-Team/Datasheets](https://github.com/Meta-Team/Datasheets) 
中有），根据系统（64位或32位）安装驱动。

## 下一步

* [工具链 - 工程配置](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE---%E5%B7%A5%E7%A8%8B%E9%85%8D%E7%BD%AE)


## 更新历史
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
* 2019.08.21 分离工程配置。 liuzikai
* 2021.07.07 更新工具链系列文档顺序。liuzikai