# 7/3 安装VMware Workstation软件
## VMware Workstation安装步骤
公众号搜索安装包 跟步骤下载安装\
链接：https://mp.weixin.qq.com/s?__biz=MzkzMTA5NjM4NA==&mid=2247559258&idx=1&sn=cbd0bbd59748aaa4f390b5d1379b8f1c&chksm=c2739a75f50413636cd1ea4d799cde122391911052f5d748e4ef0441346e085cc11f456a90a5&scene=21&ascene=78&devicetype=android-31&version=28001e44&nettype=cmnet&abtest_cookie=AAACAA%3D%3D&lang=zh_CN&countrycode=CN&exportkey=n_ChQIAhIQvGJcKrfUfkBU4yyZ1ekC3hLiAQIE97dBBAEAAAAAAMYxI0hXO3oAAAAOpnltbLcz9gKNyK89dVj0zz9Ej0raFJqa0otF%2FY2qIp3rDMH0rcfQ4TGTr0ObqzdMeyaSuYD%2B3aC5Nfjq%2FsJ57a4bToNYWRTcoutzcU70zHBnmgMZj2%2FPxOPZgyl9cYVvH9K0vFwPmCgrHQVTBjN9NfMRcaCvrtPv%2BAbASZs8K61J0uGCeXz4XEjPf6vSuAOq%2BsDqWJVh0OCaPsewo8mzz7FXJcWFXg1BaWZl6XCVb%2Bpfd4ZgEfRMdbZQUT41gsyOl501%2FSMUsXSedmc%3D&pass_ticket=SMYaIqUqoq%2F5AE8QKuqqJjVO%2B3cmusmM%2FISE5h10CLEyl8B5zBfjQair0L6fz2No&wx_header=3

## 打开EASY-EAI虚拟机过程
1.下载EASY-EAI文件夹（师兄硬盘有）到自己电脑上。（建议不安装在D盘）\
2.打开VMware，直接点击打开虚拟机，此时弹出一个窗口，选择EASY-EAI文件夹的路径，选择文件夹中的vmx文件，单击打开。\
3.点击开启此虚拟器。\
这个步骤出现报错：error：file'/boot/grub/i386-pc/normal.mod' not found.Entering rescue mode...\
![报错](https://github.com/Bin-Qian/IoTEC/assets/174588240/6fa51996-b033-4a85-8b3e-cade6da59f30)
*暂时没有找到解决方案。*

# 7/4 完成虚拟机环境配置
重新复制了EASY—EAI文件夹，顺利打开了虚拟机。报错原因应该是文件损坏或者漏了什么文件。

## 在PC端Ubuntu系统中执行run脚本，进入EASY-EAI编译环境，具体如下所示。
    cd ~/develop_environment
    ./run.sh

# 7/5 熟悉阿里云oss文档，明确API的功能
1.目标：写一套部署的API，实现在嵌入式设备上的模型部署更新、数据传输等功能。先确定详细设计方案再写代码，后期和科宇学长对接是否用go来做控制。\
2.熟悉http/https、mqtt、rtsp网络协议，重点看看mqtt能否实现需求，后期确定相对来说更适合、高效的协议进行API设计。
## 网络协议组件
## mqtt
MQTT（Message Queuing Telemetry Transport，消息队列遥测传输协议），是一种基于发布/订阅（publish/subscribe）模式的“轻量级”通讯协议。MQTT最大优点在于，用**极少的代码和有限的带宽**，为连接远程设备提供实时可靠的消息服务。作为一种低开销、低带宽占用的即时通讯协议，使其在物联网、小型设备、移动应用等方面有较广泛的应用。\
MQTT通信模型：\
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/6d85aea9-16fa-417a-8634-e4a7a41c6c1e)
> 1. 在MQTT通讯过程中，有三种身份，分别是发布者（publisher）、代理（broker）、和订阅者（subscriber）。
> 2. MQTT传输的消息分为：主题（topic）和负载（payload）两部分。
### 源码下载以及例程编译
在EASY-EAI编译环境下创建存放源码仓库的管理目录：
```
cd /opt
mkdir EASY-EAI-Toolkit
cd EASY-EAI-Toolkit
```
通过git工具，在管理目录内克隆远程仓库:
```
git clone https://github.com/EASY-EAI/EASY-EAI-Toolkit-C-Demo.git
```
进入到对应的例程目录执行编译操作，具体命令如下所示：
```
cd EASY-EAI-Toolkit-C-Demo/netProtocol-mqtt/
./build.sh //Makefile
```
### 例程运行
通过按键Ctrl+Shift+T创建一个新窗口(terminal)，执行adb shell命令，进入板卡运行环境。(没成功进入）\
进入板卡后，定位到例程上传的位置，如下所示：
```
cd /userdata/Demo
```
运行例程命令如下所示：
```
./test-mqtt_subscription
```
另外创建新窗口，执行adb shell命令，进入板卡环境。运行：
```
./test-mqtt_publish
```
### 运行效果
两个terminal之间进行通信。
_板子暂时连不上，没办法验证。_

### mosquitto.h API文档
文档链接：https://mosquitto.org/api/files/mosquitto-h.html
我认为可能用到的库函数：\
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/2f277d2f-f65e-4dd7-b6dd-cb35056e6e08)
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/58c4e9d2-7825-4120-9795-e67a8f560893)
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/a3be4620-e839-4b4d-ac8a-ac7b7c4a4bbd)


## http/https
HTTP（全称：Hyper Text Transfer Protocol，超文本传输协议）是互联网上应用最为广泛的一种网络协议，是一个客户端和服务器请求和应答标准，用于从WWW服务器传输超文本到本地的传输协议。\
而HTTPS（全称：Hyper Text Transfer Protocol over SecureSocket Layer）是以安全为目标的HTTP通道，在原有HTTP的基础上通过传输加密和身份认证（即增加SSL/TSL安全访问协议）保证了传输过程的安全性。

### 请求和响应
典型的HTTP/HTTPS通讯就是应用在浏览器与网页服务器之间，浏览器即为客户端，负责发出请求，接收报文，渲染显示效果。网页服务器即为服务器，负责应答请求，管理服务器文件、处理具体业务。而在某些情况中，HTTP可以作为信息交换的通讯规则。\
客户端需要资源时发送出来的即为请求报文，服务器接收到请求后向客户端返回的就是响应报文，HTTP规定了请求报文和响应报文的格式。\
请求报文格式如下所示。\
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/5d7c02f6-39dd-49ae-a5cb-63f9dee63463)

### 请求方法
> GET：用于检索和获取服务器的资源，请求内容会在URL上显示；
> POST：用于创建或更新服务器的内容，请求内容不会在URL上显示，而是在显示在主体内。

### 响应报文
响应报文示例如下所示，主要组成部分有：
> 状态行（包含协议版本、状态值、状态短语）；\
> 响应消息头（以键值对的形式存在，例如时间、数据类型、数据长度等）；\
> 空行（用于区分报文头和响应正文）；\
> 响应正文（对于网页而言，常见的是html代码，也可以是音视频文件、图片，通常是消息报头的Content-Type指定）。

![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/90a31083-b302-4e8a-93ea-d8357516d4bf)

# 7/6 初步了解kubeEdge，看了和项目所需功能相似的文章
文章链接：https://kubeedge.io/docs/architecture/edge/edged/ \
Edged是一个边缘节点模块，用来管理pod的生命周期，主要功能是在边缘节点部署容量化工作负载或应用程序。许多模块协同工作实现edged的功能。\
模块如下图：
![4e151b770d83312511be17f7df4c427](https://github.com/Bin-Qian/IoTEC/assets/174588240/10f2c54b-57d0-4686-8879-a47f4ede7298)
## Pod管理器的主要职责是
> 1.接收并处理来自metamanager的pod添加、删除、修改的信息。
> 2.为pod的添加和删除处理独立的工作者队列。
> 3.处理检查Worker队列的Worker例程，以执行Pod操作。
> 4.为配置预留内存
> 5.定期清理无主pod
## Pod生命周期事件生成器
主要职责：有助于监控pod的边缘状态，每秒使用探针探测pod的有效性和就绪性，并将每个pod的信息更新到pod状态管理器。

概念比较抽象，看不懂流程图。_chatgpt说kubeEdge可以用在rv1126上，但真实性存疑。_

# 了解AI Agent
AI Agent（人工智能代理）是一种能够感知环境、进行决策和执行动作的智能实体。 AI Agent也可以称为“智能体”，也可理解为“智能业务助理”，指在大模型技术驱动下，让人们以自然语言为交互方式高自动化地执行和处理专业或繁复的工作任务，从而极大程度释放人员精力。\
我的理解是类似chatgpt（？不确定）。
## 在通用部署项目中为什么需要Agent？
1. 边端自动识别云端模型的更新：边端需要检测云端目前最新的模型，并自动更换；在更换时保证边端不停止工作。——API：下载+比较+下载

# 7/7 学习进度
原有的潘伟学长给的project已经在板子上测试过，主要是通过阿里云的服务（集成了agent和云端存储为一体）实现模型、图片的上传、下载。\
## 项目需求：摒弃阿里云服务，写一套API来实现功能，包括但不限于模型、图片的上传下载。还要写一个Agent用于推送/订阅的代理。
kubeedge使用控制指令请求Agent，指令可以根据不同需求定制，用go请求服务。主要是把需要的服务一个一个包起来，使kubeedge能够直接拿来用。\
kubeedge和agent之间用mqtt协议实现通信，具体函数EASY-EAI板子给出mosquito.h，可以直接调用。\
板子作为订阅者，Agent作为代理，kubeedge作为发布者，实现mqtt的发布/订阅消息模式。
### 近期，我需要做：
1.把原来部署过的模块所实现的功能列出来，挑拣项目所需功能出来，包成服务。\
2.研究kubeedge是否能支持该芯片（rv1126），后续要用kubeedge做控制。\
3.板子连接问题有待解决，解决后先实现板子和自己电脑是否能应用mqtt协议互通。(板子接触不良问题排查）

### 板子连上后使用kubeedge的原生agent试试可不可以部署
![image](https://github.com/Bin-Qian/IoTEC/assets/174588240/55be56a2-3b8a-432f-91e9-c8f090576f13)

# 7/10 EASY-EAI的mqtt例程测试
尝试使用官方给出的demo测试能否通信，遇到问题：无法编译成功。\
修改了CMakeLists.txt的路径、新建了生成的目标文件的路径并调整权限为所有人可修改（后续可以改为私人）后，成功编译。但仍有问题：未安装mqtt服务器。\
## CMakeLists.txt修改后如下：
```
cmake_minimum_required(VERSION 2.8.4)

STRING(REGEX REPLACE ".*/(.*)" "\\1" CURRENT_FOLDER ${CMAKE_CURRENT_SOURCE_DIR} )
MESSAGE("current project: " ${CURRENT_FOLDER})

set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_CROSSCOMPILING TRUE)

cmake_host_system_information(RESULT arch_value QUERY OS_PLATFORM)

if(NOT "${arch_value}" STREQUAL "armv7l")
   include ($ENV{HOME}/develop_emvironment/files/cross.cmake)
endif()

project(${CURRENT_FOLDER})
add_definitions(-Wall)

set(toolkit_root ${CMAKE_CURRENT_SOURCE_DIR}/../easyeai-api)

# -I
set(api_inc
	${CMAKE_SOURCE_DIR}/include
	)

#--------------------------
# test-mqtt
#--------------------------
# link_directories(${CMAKE_SOURCE_DIR}/libs) #-L
add_executable(test-mqtt_publish test-mqtt_publish.c) #-o
add_executable(test-mqtt_subscription test-mqtt_subscription.c) #-o

target_link_libraries(test-mqtt_publish mosquitto    crypto ssl pthread stdc++) #-l
target_link_libraries(test-mqtt_subscription mosquitto    crypto ssl pthread stdc++) #-l

target_include_directories(test-mqtt_publish PRIVATE ${api_inc}) #-I
target_include_directories(test-mqtt_subscription PRIVATE ${api_inc}) #-I
```

## 尝试安装mqtt.server。由于无法联网，无法完成下载和安装，明天去实验室接网线试试。
安装mqtt服务器的步骤：https://blog.csdn.net/weixin_46990523/article/details/127527464?ops_request_misc=&request_id=&biz_id=102&utm_term=%E5%AE%89%E8%A3%85mosquitto%E6%9C%8D%E5%8A%A1&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-1-127527464.142^v100^pc_search_result_base9&spm=1018.2226.3001.4187
