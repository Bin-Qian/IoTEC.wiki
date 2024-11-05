# 手套机接入kubeedge目前的问题
 （1）手套机如果需要编辑，得有线连接电脑且开启虚拟机，才能进行交叉编译。

 （2）要使用手套机里的代码需要ssh远程操控，而热点分配的网段和服务器（hw3+l40）的网段不同，所以不能ping通，从而导致mqtt通讯不能实现

## 暂定计划为：
（1）先以hw3（cloud）+l40（edge）+hw1（device）为一套kubeedge系统，先将所有的代码在上面跑通，最后将代码迁移到手套机上并进行交叉编译

            
（2）将hw3+l40+手套机放在一个房间内，用一个交换机或路由器同时连接三部设备，可以互相ping通，从而跑通mqtt broker

# 使用emqx搭建mqtt broker，实现cloud对device状态实时监控
  （1）因为mqtt broker既不属于edge也不属于device，所以可以在任何一台edge和device都可以ping到的机器上搭建

  （2）在笔记本上根据博客搭建emqx

博客链接：https://blog.csdn.net/xiaolong1126626497/article/details/134280836?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522E13FC482-C6A6-43B8-9396-D1806FFC5ACB%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=E13FC482-C6A6-43B8-9396-D1806FFC5ACB&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_positive~default-1-134280836-null-null.142^v100^pc_search_result_base5&utm_term=emqx&spm=1018.2226.3001.4187

![e85c74e23b3fa13377ac26839848334](https://github.com/user-attachments/assets/76fbf24f-d195-40e1-ad5f-793ca3e727a4)

 
![2e7224526c9844b72b666042b0a1c9a](https://github.com/user-attachments/assets/b71edee1-138d-461e-9dd2-3c43812387cb)

  （3）在device和cloud编写代码，让其同时订阅一个主题，mqtt broker地址设置为搭建broker平台的ip地址，就可以一直实时监控设备状态了
![42742c647a34225272ac611962ed2a1](https://github.com/user-attachments/assets/3bd90875-aa7e-4149-879e-0179b10c0772)

![bb29407ed51189f2ffdc8895969720d](https://github.com/user-attachments/assets/ccad7112-c645-4989-a8d2-34ccd5f522d0)


# 部署设备实例（device-instance）和设备模型（device-model）
   （1） 设备实例描述设备的属性和能力，设备模型定义实际设备与模型的映射，指定 MQTT 通信通道。

   （2） 设备实例可以部署，设备模型还没调通
![image](https://github.com/user-attachments/assets/501c0204-f513-45da-bcb2-00a4863f7ae2)

# MQTT Broker改为在l40 linux设备上运行

![image](https://github.com/user-attachments/assets/4b0874ae-8f58-4ceb-9540-2d9c0a2fa92f)

![image](https://github.com/user-attachments/assets/898a228f-a3b8-4eff-820f-1b8f4b369376)


# 目前的问题：
（1） 设备的信息需要更新到device twin
（2） edgecore和cloudcore之间是怎么协调设备信息并调用设备运行模型的
（3） 仔细研究kubeedge device crd


# 11.5 
## 实现cloudcore通过k8s api控制edgecore来实现模型训练
（1）edgecore提前准备好代码、镜像和数据集，然后等待cloudcore对他执行部署，目录如下：

![image](https://github.com/user-attachments/assets/96e524ac-ea44-4eee-a24d-9cd9a2bda291)
     
（2）为了保证将训练结果返回给cloudcore,通过http，在cloud建立flasks server，设置好对应目录和端口，开启server,等待edgecore的返回结果

![image](https://github.com/user-attachments/assets/4b604511-bcd1-4feb-bf6f-6ee5a5819ad4)

![image](https://github.com/user-attachments/assets/540779ac-48ef-43fa-9e65-49f5c7de58a1)

（3）在edgecore训练代码的末尾，写好代码，准备将log发送给cloud的flask server

![image](https://github.com/user-attachments/assets/c5a859f6-2172-4369-9a8c-57f728d6b944)

（4）Cloudcore调用api，部署edgecore开启容器

![image](https://github.com/user-attachments/assets/1f8cb2cc-eaef-44f5-b9e4-9919be82c20b)

（5）Edgecore受到部署，开始响应，启动容器并训练

![image](https://github.com/user-attachments/assets/6b28d8c0-eb3f-45fa-9e24-0a72ed23aa0b)
![image](https://github.com/user-attachments/assets/39ff7b54-2738-46ee-a138-7217d4107b58)

（6）Edgecore训练完毕，并将log通过http发送到flask server，server端对应目录下出现日志

![image](https://github.com/user-attachments/assets/c6eb42a8-776b-4eec-9766-09390be9c8cc)
![image](https://github.com/user-attachments/assets/0d62b3ab-4f9a-4550-bba0-dabe73e5bf17)
![image](https://github.com/user-attachments/assets/d0b7afb9-9096-4927-961e-675b668aaf74)



