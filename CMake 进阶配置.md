## 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

* 添加一个 Toolchain 配置，命名为 arm-none-eabi
* 将 C Compiler, C++ Compiler 和 Debugger 更换为 arm-none-eabi
可执行文件一般在 `/usr/local/bin` 目录下，在文件选择窗口，可以按 Cmd+Shift+G 跳转）。

![IMAGE](resources/1600F4795BDF233191F680C56B3D4373.jpg)

## 配置 CMake Profile

Profile 允许我们在多个 CMake 配置中切换，目前工程使用 Profile 控制针对不同开发板的编译。详情参考工程编译系统简介。

File - Setting - Build, Execute, Deployment - CMake

* 添加配置 ARM-Debug，填入如下内容。CMake options 中填入的内容为：
`-DCMAKE_EXE_LINKER_FLAGS="--specs=nosys.specs"`
![](resources/2019-01-30-13-34-37.png)