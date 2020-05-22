

1. Compilation and set-up
* Create your ros2_ws and add your metapackages and packages in a src folder (similar to ROS)
```
$ mkdir -p ros2_ws/src
$ cd ros2_ws 
$ colcon build
```

* Add to your .bash_rc
```
source /opt/ros/eloquent/setup.bash
source /home/lmartinez/ros2_ws/install/local_setup.bash
```
2. ROS Basic
* Init
```
ROS1$ ros::init(argc, argv, "node");
ROS2$ rclcpp::init(argc, argv);
```
* Node Handle
```
ROS1$ ros::NodeHandle _nh;
ROS2$ rclcpp::Node::SharedPtr _nh = rclcpp::Node::make_shared("node");
```
* Spin & Rate
```
ROS1$ 
      ros::Rate rate(100);
      while(ros::ok()) {
         ros::spinOnce();
         //Something
         rate.sleep();
      }
ROS2$ 
      rclcpp::Rate rate(100);
      while(rclcpp::ok()) {
         rclcpp::spin_some(_nh);
         //Something
         rate.sleep();
      }
```
* ROS include
```
ROS1$ #include <ros/ros.h>
ROS2$ #include "rclcpp/rclcpp.hpp"
```
* Infos, Warning and Errors 
All these messages remain very similar and their variations (i.e STREAM). You only need: 
   * Add the logger
   * Change ROS for RCLCPP  
```
ROS1$  ROS_INFO("EXAMPLE");
ROS2$  RCLCPP_INFO(_nh->get_logger(),"EXAMPLE");
```
* Parameters
```
double _param_example;
ROS1$  _param_example = _nh.param<double>("param_example", _param_example);
ROS2$  _nh->declare_parameter("param_example", 0.01);
       _nh->get_parameter("param_example", _param_example);
```

	