# PuTTY 安装以及连接机器人步骤


PuTTY是一个Telnet、SSH、rlogin、纯TCP以及串行接口连接软件。

### 安装步骤

 - [下载PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
 - 选择适合自己电脑的版本
  ![4ebb9eded4acb9b5ca591b141132e041.png](en-resource://database/414:0)
  
 - 下载完成
 ![226d24cdaeb2bcd2712d9a3963f39943.png](en-resource://database/386:2)
 
 ### 蓝牙连接机器人（以下步骤请在实验室完成）
 
     - 进入屏幕左下方的“**开始**”，选择“**设置**”
     ![1c527983798f96250de2972acd693e45.png](en-resource://database/416:0)
     
     - 选择“**设备**”
     ![ddcd0433f1fb07ae8e5e6820c5f6cdb3.png](en-resource://database/418:0)
     
     - 点击“**添加蓝牙或其他设备**”
     ![2d5ed4611c4a2c2e5f9af05d278b40e1.png](en-resource://database/420:0)
     
     - 选择“**蓝牙**”
     ![8fe024479c6fa472415c219771f22774.png](en-resource://database/422:0)
     
     - 选择“**HC-05**”设备
     ![bfd813146c53cda0b96fb42f986c7ba2.png](en-resource://database/424:0)
     
     - HC-05的PIN是“**1234**”，输入后点击“连接”
     ![7728c59bd2dcfa1dab5fd24008ea3559.png](en-resource://database/426:0)
     
     - 连接成功
     ![da49b481204635a9890207639837397d.png](en-resource://database/428:0)
     
     - 查找“**设备管理器**”，点击进入
     ![5ffd58448dd0a32dcb2c7909754bcfbc.png](en-resource://database/530:0)
     -查看电脑使用的蓝牙**端口**（我的端口是COM4和COM5）
     ![5102e96d3b3e8a04d1ed366d6c228873.png](en-resource://database/532:0)
     
    - 返回桌面，双击![226d24cdaeb2bcd2712d9a3963f39943.png](en-resource://database/386:3)直接打开PuTTY
    - “**Connection type**”选“**Serial**”，将“**Speed**”设为**115200**，在“**Serial line**”输入**刚查到的端口编号**
    （只有一个端口是有效的，可能需要两个都试一下）
    ![f9ff982ff213a7933a42e308bdf71d7e.png](en-resource://database/534:0)
    
    - 设置好后点击“open”，连接成功的话应该出现以下命令框并且可以向其输入命令
    ![97f6dcd3c4f9b7e24d23b52e27455bb1.png](en-resource://database/536:0)
    
    - 输入“hello”以确保连接成功
    ![a394eae82fd8d74dc3dfa0dd828e1d34.png](en-resource://database/538:0)
    
    - 现在你可以发送指令给机器人啦！