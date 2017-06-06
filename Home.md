We-Bot 系统安装（ROS系统及软件安装）

1、软件概述
    We-Bot机器人是基于ROS系统的开源机器人。其主要依赖的操作系统是最新的Ubuntu16.04。在Ubuntu16.04的基础上安装ROS Kinetic 软件。We-Bot的所有软件已源码包的方式在GitHub上开源，并通过Catkin的方式编译安装。

2、 ROS 系统安装
    ROS系统安装的前提是安装Ubuntu16.04系统。目前研究者普遍采用安装双系统的方式，即Ubuntu 与Windows双系统。具体的安装方式可以看我的博客：[http://blog.csdn.net/allen_cang/article/details/72877138](http://blog.csdn.net/allen_cang/article/details/72877138)
    
2.1 安装ROS

2.1.1 安装软件仓库
    配置你的 Ubuntu 软件仓库(repositories) 以允许 "restricted"、"universe" 和 "multiverse"这三种安装模式。

![](https://help.ubuntu.com/community/Repositories/Ubuntu?action=AttachFile&do=get&target=Software+Sources.png)

2.1.2 添加 sources.list
    在Ubuntu的Terminal中输入下面的命令，添加sources.list：

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

2.1.3 添加Keys
    
    在Ubuntu的Terminal中输入下面的命令，添加Keys：

    sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116

2.1.4 安装

    首先，确保你的Debian软件包索引是最新的： 

    sudo apt-get update

    ROS中有很多各种函数库和工具，我们提供了四种默认安装方式，你也可以单独安装某个特定软件包。 但是我们推荐初学者和研究者采用完整安装。
    桌面完整版安装：（推荐） 包含ROS、rqt、rviz、通用机器人函数库、2D/3D仿真器、导航以及2D/3D感知功能。 

    sudo apt-get install ros-kinetic-desktop-full
    
2.1.5 初始化 rosdep

    在开始使用ROS之前你还需要初始化rosdep。rosdep可以方便在你需要编译某些源码的时候为其安装一些系统依赖，同时也是某些ROS核心功能组件所必需用到的工具。 

    sudo rosdep init

    rosdep update
    
2.1.6 环境配置
    如果每次打开一个新的终端时ROS环境变量都能够自动配置好（即添加到bash会话中），那将会方便很多： 

    echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc

    source ~/.bashrc
    
2.1.7 安装 rosinstall
    rosinstall 是ROS中一个独立分开的常用命令行工具，它可以方便让你通过一条命令就可以给某个ROS软件包下载很多源码树。

要在ubuntu上安装这个工具，请运行： 

    sudo apt-get install python-rosinstall

2.1.8 安装完成和安装验证

    打开一个新的终端：输入 roscore

    