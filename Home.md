Welcome to the navi-v2 wiki!

To start the ros node manager, run

```bash
roscore
```
To launch the zed:
```bash
source ~/catkin_ws/devel/setup.bash
roslaunch zed_wrapper zed.launch
```
To launch the lidar:
```bash
rosparam set urg_node/serial_port /dev/ttyACM0
rosrun urg_node urg_node
```