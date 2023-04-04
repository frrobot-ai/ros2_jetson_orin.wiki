## turtlesim测试
进入container之后，首先安装turtlesim包测试ROS2是否能正常运行：
```bash
sudo apt update

sudo apt install ros-foxy-turtlesim
```
检查安装是否成功：
```bash
ros2 pkg executables turtlesim
```
成功则返回结果：
```bash
turtlesim draw_square
turtlesim mimic
turtlesim turtle_teleop_key
turtlesim turtlesim_node
```
[turtlesim的使用教程](https://docs.ros.org/en/foxy/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim/Introducing-Turtlesim.html#install-turtlesim)

## rqt工具安装
安装rqt工具:
```bash
sudo apt update

sudo apt install ~nros-foxy-rqt*
```
运行rqt:
```bash
rqt
```
