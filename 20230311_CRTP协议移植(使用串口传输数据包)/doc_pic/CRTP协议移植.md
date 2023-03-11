# CRTP协议移植

## 1. 协议分析

参考资料：

crazyflie-CRTP解析：https://www.ngui.cc/51cto/show-724815.html?action=onClick

```shell
为了和Crazyflie通信，Crazyflie飞控中提出一种高层次的协议叫做CRTP(Crazy RealTime Protocol)。这种简单的协议使用一些可以收发数据的双向目标端口，但是大都时候通信由主机发起。
```



官方文档：https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/crtp/



### 1.1 协议层次

```shell
+-------------------+
+     Subsystems    +   <- Log/Param/Commander/...
+-------------------+
+       CRTP        +   <- (port, channel, payload)
+-------------------+
+       Link        +   <- Radio link or USB link
+-------------------+   
+  Physical medium  +   <- radio or USB
+-------------------+
```



### 1.2 数据包格式

![image-20230311182641167](pic/01_packet_format.png)

一个数据包大小是32字节：

* size：表示后面data数组里有效数据的长度，占据1字节
* header：里面含有channel、port，占据1字节
* data：30字节的buffer，用来存放数据

### 1.3 怎么传递数据包

构造一个链路层结构体：

![image-20230311184128149](pic/02_link_opr.ong)

示例：

![image-20230311184201246](pic/03_usblinkop.png)



### 1.4 示例: 使用UART传输数据包

