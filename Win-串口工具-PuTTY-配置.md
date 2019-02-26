更新历史

* 2019.02.26 首次发布 电饭锅

# PuTTY 安装以及连接机器人步骤

PuTTY是一个Telnet、SSH、rlogin、纯TCP以及串行接口连接软件。

### 安装步骤

 - [下载PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
 - 选择适合自己电脑的版本!
  
  ![IMAGE](resources/putty_2.jpg)
  
 - 下载完成

![IMAGE](resources/putty_1.jpg)
 
 ### 蓝牙连接机器人（以下步骤请在实验室完成）

- 进入屏幕左下方的“**开始**”，选择“**设置**”

![IMAGE](resources/putty_4.jpg)   
- 选择“**设备**”

![IMAGE](resources/putty_5.jpg)

- 点击“**添加蓝牙或其他设备**”

![IMAGE](resources/putty_6.jpg)

- 选择“**蓝牙**”

![IMAGE](resources/putty_7.jpg)
     
- 选择“**HC-05**”设备

![IMAGE](resources/putty_8.jpg)
     
- HC-05的PIN是“**1234**”，输入后点击“连接”

![IMAGE](resources/putty_9.jpg)
     
- 连接成功

![IMAGE](resources/putty_10.jpg)
     
- 查找“**设备管理器**”，点击进入

![IMAGE](resources/putty_11.jpg)

-查看电脑使用的蓝牙**端口**（我的端口是COM4和COM5）

![IMAGE](resources/putty_12.jpg)
     
- 返回桌面，双击![IMAGE](resources/putty_1.jpg)直接打开PuTTY

- “**Connection type**”选“**Serial**”，将“**Speed**”设为**115200**，在“**Serial line**”输入**刚查到的端口编号**（只有一个端口是有效的，可能需要两个都试一下）

![IMAGE](resources/putty_3.jpg)
    
- 设置好后点击“open”，连接成功的话应该出现以下命令框并且可以向其输入命令

![IMAGE](resources/putty_13.jpg)
    
- 输入“hello”以确保连接成功

![IMAGE](resources/putty_14.jpg)
    
- 现在你可以发送指令给机器人啦！