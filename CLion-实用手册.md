# 目录
- [目录](#目录)
- [代码编辑类](#代码编辑类)
  - [Refactor - Rename](#refactor---rename)
  - [Reformat Code](#reformat-code)
  - [Surround With...](#surround-with)
  - [Paste from History...](#paste-from-history)
- [定位类](#定位类)
  - [快速跳转](#快速跳转)
  - [Find Usage](#find-usage)
  - [Find Everywhere](#find-everywhere)
- [版本控制](#版本控制)
  - [Git 命令菜单](#git-命令菜单)

# 代码编辑类

## Refactor - Rename

重命名光标所在的变量、宏、方法等。

* Shift + F6 (Mac & Win)

![](resources/2019-06-28-17-50-16.png)

一般来讲，CLion 的 Refactor 都是稳的，但一些过于常用的名称，例如图中所示的 `start`，可能会翻车...例如改到其他模块的 start()，甚至是 ChibiOS 的 start()，在 Git Commit 的时候注意留意以下。

## Reformat Code

快速整理当前文件代码/选中代码。

* Cmd + Opt + L (Mac)

## Surround With...

快速在选定代码两端包围特定内容。

* Cmd + Opt + T (Mac)

![](resources/2019-06-27-16-34-01.png)

![](resources/2019-06-27-16-34-24.png)

## Paste from History...

从剪贴板历史粘贴，例如粘贴上一个复制的东西

* Cmd + Shift + V (Mac & Win)

# 定位类

## 快速跳转

这个就不用多说了吧

* Cmd + 单击 (Mac)
* Ctrl + 单击 (Win)

## Find Usage

查找光标所在的变量、宏、方法等的使用的地方。

* Opt + F7 (Mac)
* Alt + F7 (Win)

![](resources/2019-06-28-17-54-04.png)

## Find Everywhere

在整个工程中寻找变量、宏、方法、文件等。

* 双击 Shift (Mac & Win)

![](resources/2019-06-28-17-58-22.png)

# 版本控制

## Git 命令菜单

* Control + V (Mac)

![](resources/2019-06-28-18-02-55.png)
