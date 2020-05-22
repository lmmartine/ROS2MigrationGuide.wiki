Before migrate the msg, srv and action definition check that the package that provide them is include as a dependency in the CMakelist and package.xml (See )

1. Includes
* Between the package and the file add the type (msg, srv or action)
* Change the name of the file (those in CamelCase) to lowercase and add underscore between each word
* Change .h to .hpp
```
ROS1$ #include <geometry_msgs/PointStamped.h> 
ROS2$ #include <geometry_msgs/msg/point_stamped.hpp>`
```
2. Definitions
* Add the type (msg, srv or action) into the namespace of all the instances.
```
ROS1$ geometry_msgs::PointStamped pose_example
ROS2$ geometry_msgs::msg::PointStamped pose_example
```
3. For Actions
* Add the (goal, result, feedback) into the namespace 
```
ROS1$ package::ActionExampleGoal pose_example
ROS2$ package::action::ActionExample::Goal pose_example
```
* Change the ConstPtr
```
ROS1$ package::ActionExampleGoal::ConstPtr
ROS2$ std::shared_ptr<package::action::ActionExample::Goal>
```