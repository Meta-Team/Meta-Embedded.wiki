工具链 - CMake 进阶配置
===

本文介绍了如何使用 CMake Profile 编译针对不同开发板的程序。

前置阅读资料：[工具链 - 简介](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE---%E7%AE%80%E4%BB%8B) 、[工具链 - CMake 构建系统简介](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE---CMake-%E6%9E%84%E5%BB%BA%E7%B3%BB%E7%BB%9F%E7%AE%80%E4%BB%8B)、[工具链 - 工程配置](https://github.com/Meta-Team/Meta-Infantry/wiki/%E5%B7%A5%E5%85%B7%E9%93%BE---%E5%B7%A5%E7%A8%8B%E9%85%8D%E7%BD%AE)

- [工具链 - CMake 进阶配置](#工具链---cmake-进阶配置)
  - [CMake Profile](#cmake-profile)
  - [配置 CMake Profile](#配置-cmake-profile)
    - [Build Type](#build-type)
    - [CMake Option](#cmake-option)
  - [附录： 配置工具链](#附录-配置工具链)
  - [更新历史](#更新历史)

## CMake Profile

CLion 说明是这样描述 CMake Profile 的：
> In CLion, all the settings required for building a project are incorporated in a CMake profile. It accumulates toolchains, build types, CMake options, and environment variables (in other words, the compiler, linker, and CMake settings). You can create multiple profiles with different build types and toolchains:

在本工程中，由于 CMakeLists.txt 现已包含工具链配置，故不需要通过 CLion 配置 Toolchain（CLion 中的配置会被 CMakeLists.txt 中的配置覆盖），相关内容在本文配置末尾，作为参考。

而在 CLion 的 CMake 选项卡中，除了工具链，还有以下内容可以配置：
* Build Type。这个可以决定工程编译时的优化选项。
* Option。通过指定这一内容，可以向 CMake 传递额外的参数，我们通过改变 Option 控制编译的目标开发板。


## 配置 CMake Profile

File - Preferences(Setting) - Build, Execute, Deployment - CMake

此处可以新建多个 Profile。每个 Profile 可以组合以下选项：

### Build Type
* Debug：此 Build Type 会使用 -O0 -g 作为编译参数，用于开发过程中。
* Release：此 Build Type 会使用 -Os 作为编译参数，用于发布。

### CMake Option
此处可以从外部向 CMake 传入参数。
* `-DBOARD_NAME="rm_board_2017"`: 使用 RM 2017 开发版。
* `-DBOARD_NAME="rm_board_2018_a"`: 使用 RM 2018 A型 开发版。

以上选项组合可以得到不同的 Profile。

例如，保存用于两个开发板的 Debug 配置：
![](resources/2019-02-13-19-44-57.png)

## 附录： 配置工具链

File - Setting - Build, Execute, Deployment - Toolchains

* 添加一个 Toolchain 配置，命名为 arm-none-eabi
* 将 C Compiler, C++ Compiler 和 Debugger 更换为 arm-none-eabi
可执行文件一般在 `/usr/local/bin` 目录下，在文件选择窗口，可以按 Cmd+Shift+G 跳转）。

![IMAGE](resources/1600F4795BDF233191F680C56B3D4373.jpg)

## 更新历史
* 2019.02.13 初次发布。 liuzikai
* 2021.07.07 更新工具链系列文档顺序。liuzikai