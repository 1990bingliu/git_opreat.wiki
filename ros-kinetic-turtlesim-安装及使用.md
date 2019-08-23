

# step.1 install
# sudo apt-get install ros-kinetic-turtlesim 

#step.2 start
roscore
rosrun turtlesim turtlesim_node
rosrun turtlesim turtle_teleop_key

#step.3 install rosbridge& running rosbridge
#sudo apt-get install ros-<rosdistro>-rosbridge-suite
#source /opt/ros/<rosdistro>/setup.bash

#step.4 luanch rosbridge
roslaunch rosbridge_server rosbridge_websocket.launch

#rostopic list
#rostopic info /turtle1/cmd_vel
#rostopic echo /turtle1/cmd_vel
#rostopic rostopic pub 
#rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 1 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'


#rosservice list
#rosservice info /spawn
#rosservice call /spawn 0 0 0 "turtle2"

#rosparam list
#rosparam get background_b
#rosparam set background_b 111

