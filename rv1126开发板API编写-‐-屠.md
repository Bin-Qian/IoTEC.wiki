## 7/3 安装VMware Workstation软件
### VMware Workstation安装步骤
公众号搜索安装包 跟步骤下载安装\
链接：https://mp.weixin.qq.com/s?__biz=MzkzMTA5NjM4NA==&mid=2247559258&idx=1&sn=cbd0bbd59748aaa4f390b5d1379b8f1c&chksm=c2739a75f50413636cd1ea4d799cde122391911052f5d748e4ef0441346e085cc11f456a90a5&scene=21&ascene=78&devicetype=android-31&version=28001e44&nettype=cmnet&abtest_cookie=AAACAA%3D%3D&lang=zh_CN&countrycode=CN&exportkey=n_ChQIAhIQvGJcKrfUfkBU4yyZ1ekC3hLiAQIE97dBBAEAAAAAAMYxI0hXO3oAAAAOpnltbLcz9gKNyK89dVj0zz9Ej0raFJqa0otF%2FY2qIp3rDMH0rcfQ4TGTr0ObqzdMeyaSuYD%2B3aC5Nfjq%2FsJ57a4bToNYWRTcoutzcU70zHBnmgMZj2%2FPxOPZgyl9cYVvH9K0vFwPmCgrHQVTBjN9NfMRcaCvrtPv%2BAbASZs8K61J0uGCeXz4XEjPf6vSuAOq%2BsDqWJVh0OCaPsewo8mzz7FXJcWFXg1BaWZl6XCVb%2Bpfd4ZgEfRMdbZQUT41gsyOl501%2FSMUsXSedmc%3D&pass_ticket=SMYaIqUqoq%2F5AE8QKuqqJjVO%2B3cmusmM%2FISE5h10CLEyl8B5zBfjQair0L6fz2No&wx_header=3

### 打开EASY-EAI虚拟机过程
1.下载EASY-EAI文件夹（师兄硬盘有）到自己电脑上。（建议不安装在D盘）\
2.打开VMware，直接点击打开虚拟机，此时弹出一个窗口，选择EASY-EAI文件夹的路径，选择文件夹中的vmx文件，单击打开。\
3.点击开启此虚拟器。\
这个步骤出现报错：error：file'/boot/grub/i386-pc/normal.mod' not found.Entering rescue mode...\
![报错](https://github.com/Bin-Qian/IoTEC/assets/174588240/6fa51996-b033-4a85-8b3e-cade6da59f30)
*暂时没有找到解决方案。*

## 7/4 完成虚拟机环境配置
重新复制了EASY—EAI文件夹，顺利打开了虚拟机。报错原因应该是文件损坏或者漏了什么文件。

## 7/5 熟悉阿里云oss文档，明确API的功能
1.目标：写一套部署的API，实现在嵌入式设备上的模型部署更新、数据传输等功能。先确定详细设计方案再写代码，后期和科宇学长对接是否用go来做控制。\
2.熟悉http/https、mqtt、rtsp网络协议，重点看看mqtt能否实现需求，后期确定相对来说更适合、高效的协议进行API设计。\