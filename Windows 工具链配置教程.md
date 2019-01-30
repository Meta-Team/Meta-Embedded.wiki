本文将介绍 Windows 环境下工具链的配置，主要包含以下组建的安装及配置：
* CLion
* MinGW
* GCC-ARM-NONE-EABI
* OpenOCD
* Git for Windows
* 工程配置

Versions
* 2018.11.10 Initial Version. liuzikai
* 2018.11.20 Revise instructions of project files. liuzikai
* 2019.1.11 Small updates. liuzikai

<br>

# CLion 的安装及配置
## 下载CLion for Windows
[CLion: A Cross-Platform IDE for C and C++ by JetBrains](https://www.jetbrains.com/clion/)
## 同时，在JetBrain官网上使用学校邮箱注册一个账号，以获得免费使用期限。
## 安装 CLion
## 初次使用配置：
首次打开，CLion会要求激活，填入使用学校邮箱注册的账号：
![IMAGE](resources/40DFC48C1198083DBC6B2F3BC3CC80A0.jpg =874x884)

选择安装插件，请注意，如果对这些插件不了解，请不要随意安装，尤其是第一个Vim插件：
![IMAGE](resources/4AC5C5D8406374FDCC57293A7ECA061B.jpg =1652x1384)

安装完成后，CLion打开：
![IMAGE](resources/2070D7B3244FA530C5341943D51298E0.jpg =1316x850)

<br>

# MinGW 的安装及配置
[MinGW](http://www.mingw.org)，是 Minimalist GNUfor Windows 的缩写，是适用于 Windows 平台的 GNU 工具集。

## 下载并安装 MinGW

[Download File List - MinGW - Minimalist GNU for Windows - OSDN](https://osdn.net/projects/mingw/releases/)

使用 MinGW Installation Manager (mingw-get) 版本
![IMAGE](resources/C7A63D7EDFDA59B0ABCB56817158C98D.jpg =440x74)

使用默认选项安装。

## 使用 MinGW Installation Manager 安装必要的工具

MinGW Installation Manager 如图：
![IMAGE](resources/AC37FDF7F0B153EB6D5FCC9170B90F65.jpg =2168x1224)

另外，也可以从开始菜单打开 MinGW Installation Manager
![IMAGE](resources/70EFCB02354EAA1143CF8780D8FD9B81.jpg =504x78)

右键选择安装以下的包：

* mingw32-base-bin
* mingw32-gcc-g++-bin
* mingw32-make-bin
* msys-base-bin

（这几个包中包含了许多其他包，不需要手动取消）

![IMAGE](resources/E927CEA2A717DA9540E6F092143AE7CD.jpg =1084x231)

![IMAGE](resources/BF77BA44F5377898A33262E4266F08F4.jpg =1050x492)

## 应用更改

![IMAGE](resources/11F00B124928C570FB17D1E33BB0A220.jpg =257x186)

之后  MinGW Installation Manager 会自动进行下载与安装，这一过程可能耗时较长，建议在网络条件较好的环境下进行，或使用代理。

![IMAGE](resources/698D289E6575E2C7E2128E638792A97E.jpg =1282x542)

## 配置环境变量

![IMAGE](resources/9D74EC9ACD6A28149D98DB1811CE67DF.jpg =2880x1800)

增加：
* `C:\MinGW\msys\1.0\bin`
* `C:\MinGW\bin`

<br>

# GCC-ARM-NONE-EABI 的安装及配置

## 下载 GCC-ARM-NONE-EABI
[GNU Arm Embedded Toolchain | Downloads – Arm Developer](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

根据操作系统选择对应的版本：
![IMAGE](resources/90E0D15EED45416A4D1B84CCFB597AA4.jpg =2654x1370)

## 安装
## 增加环境变量

找到安装目录，将 bin 文件夹增加到环境变量，我的安装目录：

* `C:\Program Files (x86)\GNU Tools Arm Embedded\7 2018-q2-update\bin`

<br>

# OpenOCD 的安装及配置

OpenOCD 全称是 Open On-Chip Debugger，是一个开源的单片机工具，配合仿真器（adapter）使用，提供烧录程序、 reset 单片机、远程调试等功能。

## 下载 OpenOCD for Windows
[Download OpenOCD for Windows](http://gnutoolchains.com/arm-eabi/openocd/)

![IMAGE](resources/B135975D3814546C9E8A458D9DA1912C.jpg =2314x860)

## 解压，并将文件夹放置至系统盘某个位置

以下以 `C:\Utilities\OpenOCD-20180728` 为例。

## 设置环境变量

将 bin 文件夹增加到环境变量：

* `C:\Utilities\OpenOCD-20180728\bin`

<br>

# 确认环境变量

到目前为止，环境变量应与下图类似：
![IMAGE](resources/75B5BDA96B60A1822792E98046B41F6B.jpg =1002x1086)

注意环境变量的顺序可能影响编译，如果出现编译出现问题请尝试更改环境变量的顺序。

<br>

# Git for Windows 的安装及配置

## 下载 Git for Windows
[Git for Windows](https://gitforwindows.org/)

## 安装

# 工程配置

## 下载工程

这里以 Insouled_ChibiOS_CPP 的 RM_Board分支为例。但也适用于最新工程（例如 Meta-Infantry）

获取工程，推荐使用 git clone 的方式，之后的研发过程也必须使用 git 做版本控制。但在使用之前，需要在本地进行一些配置。在此不作赘述，请自行搜索 git 配置的相关资料。

另外，请将工程目录放置在**没有中文字符、空格**的路径下。

## 使用 CLion 打开工程

## 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

![IMAGE](resources/BF1F9EB06ABDD4121EA695947FBB00B4.jpg =2412x1432)

File - Setting - Build, Execute, Deployment - CMake

![IMAGE](resources/8A4140CB14049782D33EE6623562CB86.jpg =2414x1428)

CMake Options 中填入的内容为：
`-DCMAKE_EXE_LINKER_FLAGS="--specs=nosys.specs" -DCMAKE_SYSTEM_NAME=Generic`

## 确认 CMake 配置成功

![IMAGE](resources/2BC60DD60D38E88768886537E3157A8D.jpg =717x274)

如果需要重新加载 CMake ，可通过 Tools - CMake - Reset Cache and Reload Project.

![IMAGE](resources/3860E76344A0F2F6A783C2A216EEEDBC.jpg =407x240)

PS: CMake 自动配置时会调用编译器编译一个测试程序，该行为可能被各类杀毒软件判定为危险行为，需要手动放行，如 Windows Defender ：

![IMAGE](resources/BC5625E6E0959A8A789D853A89E8EB00.jpg =2880x1800)

## 尝试编译

选择 `Main | Debug` 进行编译:
![IMAGE](resources/ABC1FC19B6E87BB86770E948C2E8E2F2.jpg =157x37)

编译成功则会有类似如下结果：
![IMAGE](resources/A00FC55378CF90971869560E60A7DC67.jpg =510x328)

## 配置 Run/Debug Configuration

在 `Main | Debug` 的下拉菜单中选择 Edit Configurations.

将 Main 的配置更改为：
![IMAGE](resources/08BEA3263FC173696E0E7966B1642F8C.jpg =2174x1386)

* Executable: 手动选择 openocd.exe
* Program arguments: `-f RM_Board_2017.cfg -c "reset_config trst_only combined" -c "program ../dev/.build/ch.elf verify reset exit"`
* Working directory: 工程目录下的 config 文件夹的**绝对**路径


## 尝试运行

点击运行，如果此时程序没有连接开发版，会有类似这样的提示：
![IMAGE](resources/E3D446EDFB850DA49B0325A467C9975E.jpg =1084x538)

**但不会出现诸如找不到文件之类的错误。**

如果上传成功，会有类似这样的提示：
![IMAGE](resources/D27266B1D09BFAD86E17B713463E4D72.jpg)

<br>

# 附录：（在 Linux 子系统内）直接使用 make 而不使用 CMake 和 CLion 的方法

该方案不如完整的工具链便捷，也会导致不能使用内置好的编译方案（如单元测试等）。如果选用这种方案，请在工程的 dev 目录下执行 `make UNIT_TEST=NONE`

UNIT_TEST 参数是为了方便单元测试而引入的，NONE 即是编译主程序，具体内容参考 CMakeLists.txt 和 dev.mk。

另一个target——clean_make则是调用make的clean命令，清理编译产生的文件。