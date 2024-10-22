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
   
  （3）在device和cloud编写代码，让其同时订阅一个主题，mqtt broker地址设置为搭建broker平台的ip地址，就可以一直实时监控设备状态了