We-Bot 系统安装（ROS系统及软件安装）

1、软件概述
    We-Bot机器人是基于ROS系统的开源机器人。其主要依赖的操作系统是最新的Ubuntu16.04。在Ubuntu16.04的基础上安装ROS Kinetic 软件。We-Bot的所有软件已源码包的方式在GitHub上开源，并通过Catkin的方式编译安装。

2、 ROS 系统安装
    ROS系统安装的前提是安装Ubuntu16.04系统。目前研究者普遍采用安装双系统的方式，即Ubuntu 与Windows双系统。具体的安装方式可以看我的博客：

2.1 安装ROS

2.1.1 安装软件仓库
    配置你的 Ubuntu 软件仓库(repositories) 以允许 "restricted"、"universe" 和 "multiverse"这三种安装模式。

![](https://help.ubuntu.com/community/Repositories/Ubuntu?action=AttachFile&do=get&target=Software+Sources.png)
