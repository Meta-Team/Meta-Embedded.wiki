本文将介绍CLion的远程调试（Remote Debug）配置，实现在CLion内调试程序。

承接 [CLion Basic Setup](quiver:///notes/47B151BD-419F-4BCD-80A4-EFB1022EED83) 。

更新：
2018.8.2 加入Pipe连接方式。
2019.1.11 小更新。

# GDB、OpenOCD与CLion
---
## GDB
大家可能都习惯了各种 IDE 中的调试工具，知道如何设置断点、Step in/out、查看变量等，但不一定有听说过 GDB 。GDB，是指 the GNU Project debugger，是一个开源的 Linux 平台下常用的 debugger，支持多种语言，IDE能实现的运行、暂停、设置断点、查看变量等，GDB统统都能实现，只是 GDB 是一个命令行工具，不如 IDE 直观易用。

CLion 的调试功能是基于 GDB 的，和 CMake 类似，CLion 相当于 GDB 的 wrapper，向下与 GDB 交互，向上与用户交互。

我们需要使用 ARM 工具链中提供的 arm-none-eabi-gdb 工具，这是专为 ARM 系统设计的 GDB 工具，但用法与普通 GDB 相似。

## 远程调试 Remote Debugging
在本机上编写程序，运行程序、调试程序的设备都是本机。然而，对于一些系统，其通用性或性能达不到本机调试的需求，就比如我们的嵌入式系统，它的性能、IO都非常有限，也不搭载运行 GDB 所需要的环境，这个时候，我们就需要运用远程调试（Remote Debugging）。

在和烧录程序类似，在 PC 上调试 MCU 需要一些中间部件，Adapter 作为 PC 和 MCU 之间的硬件接口，OpenOCD 则负责电脑端与 Adapter 之间的信息交换，同时作为 GDB 的服务端（Server），GDB 与之交互，而 CLion 则作为用户与 GDB 的中间层，如下图所示。

![IMAGE](resources/EACF5101E9201987F0576A2CF03E01A4.jpg)

## OpenOCD 与 GDB 的信息交互

OpenOCD 首先会通过 Adapter 与 MCU 建立链接，同时作为服务端（Server），它与 GDB 之间可通过不同的方式通信，包括管道 Pipe（A）和 TCP 连接（B）。接下来会分别介绍这两种方式，选用一种即可。

<br><br>

# 在CLion中部署远程调试
---
## A. Pipe 管道连接（推荐）

### Part 1. 修改 openocd\_connect\_with\_pipe.sh
打开 openocd\_connect\_with\_pipe.sh，将其中第12行 `cd` 后的内容改为工程的绝对路径。需要这一步操作的原因是目前 CLion 的 Remote DBG 运行 arm-none-eabi-gdb 时的 Working Directory 十分诡异，竟然是在 CLion.app 里面，必须使用绝对路径。

### Part 2. 添加 Remote DBG 配置
1. 右上角Target下拉菜单中选择 Edit Configurations
2. 添加一个 GDB Remote Debug 配置，命名为 ST-Link DBG Pipe
3. GDB 选择 arm-none-eabi-gdb
4. 'target remote‘ args 中填入 `| sh (工程目录)/openocd_connect_with_pipe.sh` 注意，这里也需要用绝对路径。
5. Symbol file选择 ‘dev/.build/ch.elf’
PS：.build 目录在 Finder 中是不可见的，可通过 Cmd+Shift+G 手动跳转进去
PPS：需要执行一次编译才有这个文件
6. 取消勾选 Show this page
否则，每次点击调试按钮后都会弹出这个选项窗口。

![IMAGE](resources/BFCB26E3C14AC20BBC06C259C556490C.jpg)
## B. TCP连接

### Part 1. 将 OpenOCD 设置为 External Tool
正如之前所说，OpenOCD 相当于一个服务器，我们需要先单独运行它，使其与 MCU 建立链接，然后再通过 TCP 与 GDB 建立链接。在 CLion 中我们可以将其设置为 External Tool。

1. CLion - Preference - Tools - External Tools
2. 添加一个名为 OpenOCD\_Server 的工具，将 Program 选择为 `config/openocd_connect.sh`

![IMAGE](resources/E59C685DCFD44BA3F9A0C80D2FAE0676.jpg)

### Part 2. 添加 Remote DBG 配置
1. 右上角Target下拉菜单中选择 Edit Configurations
2. 添加一个 GDB Remote Debug 配置，命名为 ST-Link DBG
3. GDB 选择 arm-none-eabi-gdb
4. 'target remote‘ args 中填入 `localhost:3333`
 5. Symbol file 选择 ‘dev/.build/ch.elf’
PS：.build 目录在 Finder 中是不可见的，可通过 Cmd+Shift+G 手动跳转进去
PPS：需要执行一次编译才有这个文件
6. 取消勾选 Show this page
否则，每次点击调试按钮后都会弹出这个选项窗口。

![IMAGE](resources/783E28A808372167D3F330E21134138A.jpg)

<br><br>

# 别急，还有一步
---
在尝试调试之前，我们还有一步操作要做——关闭编译优化。众所周知，现代编译器会自动对程序进行大量的优化，但在调试时这可不是好事，因为它可能导致代码运行顺序错乱、断点无效等问题。在调试之前，我们需要在 `dev/Makefile` 中关闭编译器优化。

![IMAGE](resources/D47878848104FB26C78DB77E216EDEBE.jpg)

<br><br>

# 现在，尝试一下吧
---

1. 连接上开发版，上传一次程序
**请注意，Remote Debug 不含编译、上传程序，如果代码有更改请先手动上传一次程序！**

## A. 管道Pipe连接
2. 左上角的 Target 列表选中 ST-Link GDB Pipe，点击调试
如果连接成功，将会有如下信息，同时 ST-Link 上的指示灯会持续闪烁。

如果连接失败，则是这样的：

![IMAGE](resources/11C3D89F35473B903483FDC8A30509B2.jpg)

OpenOCD 的日志文件写入工程目录下的 openocd.log。

## B. TCP连接

2. 启动 External Tool
Tools - External Tools - OpenOCDServer

![IMAGE](resources/287F8D66E4D3BE5BAD1900000E64B4D6.jpg)

如果连接成功，将会有如下信息，同时 ST-Link 上的指示灯会持续闪烁。

![IMAGE](resources/04D682CC3A981DB2F5E05420D0BDE6E0.jpg)

此时 OpenOCD 保持运行，等待 GDB 的连接。

如果连接失败，则是这样的：

![IMAGE](resources/F9637697524AE49727C8A6A7A95DEE15.jpg)

3. 左上角的 Target 列表选中 ST-Link GDB，点击调试

![IMAGE](resources/BD8F0457EB8F69A54F1A9F19A5E4AFF8.jpg)

---

## 调试窗口

![IMAGE](resources/AA0B83D539374B53EA7C21546D69EC2A.jpg)

![IMAGE](resources/38AA2363F58BCD0FA9EF1B50397BEE34.jpg)

## 设置断点

未运行 Remote DBG 之前：

![IMAGE](resources/D710770708A006E0D7BC9CA044F6E71D.jpg)

运行 Remote DBG 之后：

![IMAGE](resources/E013D1502AF5F96AACC7C2895D7C5CEA.jpg)

断点中间的勾表示断点已被成功设置。程序停在断点处。

## 停止调试

![IMAGE](resources/8C305867E9613E2981C3BF787089D30C.jpg)

这将同时停止 OpenOCD 服务端和 Remote DBG。

# 其他
请参见 [DBG Advanced](quiver:///notes/B49687CA-E7D7-4047-8321-9653C0C18FC1)。