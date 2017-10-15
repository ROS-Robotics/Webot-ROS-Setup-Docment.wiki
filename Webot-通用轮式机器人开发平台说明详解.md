
# 通用轮式底盘的结构设计
![](http://www.easy-water.cn/robot/img/robot.jpg)

![](http://www.easy-water.cn/img/bridge1_v3.png)

[![Watch the video](http://www.easy-water.cn/robot/img/robot.jpg)](http://www.easy-water.cn/robot/video/wx_control.mp4)

**1. 底盘尺寸： 长45cm：宽45cm：高60cm。 材料：全金属不锈钢件加工而成**

       基本技术指标
       底盘自重：15公斤。 
       标准载重：20-30公斤。
       最大负重: 60公斤。
       最大行驶速度：2米/秒
       两轮运转时电机平均总功耗： 1.5A@24V
       待机时两轮电机平均总功耗： 0.1A@24V


      
   **底盘设计分为三层：**

   第一层：前后安装两个万向轮，左右安装两个直驱6.5寸轮毂电机主动轮，因为无减速器，所以速度响应快，运动过程安静完全无噪音同时底盘空间利用率高，底盘中间位置可用于安装电池。

   通用底盘主动轮减震设计效果图

[![Watch the video](http://www.easy-water.cn/robot/img/wheel.png)](http://www.easy-water.cn/robot/video/VID_reducer.mp4)


   第二层：放置主控器，激光雷达以及3个测距传感器等电子模块，同时第二层还是可折翻设计方便安装底层的电池等设备。

[![Watch the video](http://www.easy-water.cn/robot/img/floor2.png)](http://www.easy-water.cn/robot/video/wx_anzhuang.mp4)

   第三层：扩展平台可以用来放置电脑，摄像头等设备。

[![Watch the video](http://www.easy-water.cn/robot/img/floor3.png)](http://www.easy-water.cn/robot/video/wx_all.mp4)



**2.控制系统组成**
  
底盘控制系统由IMU 惯导传感器和控制器以及两轮电机驱动器组成。
Robot Drive-Kit 套件组成说明：https://github.com/ROS-Robotics/ros_drv_bridge/wiki/ROS_DRV_BRIDGE_README 

电机高低速测试

[![Watch the video](http://www.easy-water.cn/robot/img/motor.png)](http://www.easy-water.cn/robot/video/motor.mp4)



遥控器测试

[![Watch the video](http://www.easy-water.cn/robot/img/floor3.png)](http://www.easy-water.cn/robot/video/wx_control.mp4)

使用手机APP 控制底盘运动

[![Watch the video](http://www.easy-water.cn/robot/img/cell.png)](http://www.easy-water.cn/robot/video/cell.mp4)

产生点云的演示效果
![](http://www.easy-water.cn/robot/img/floor3.png)
[![Watch the video](http://www.easy-water.cn/robot/img/floor3.png)](http://www.easy-water.cn/robot/video/wx_pcl.mp4)




 