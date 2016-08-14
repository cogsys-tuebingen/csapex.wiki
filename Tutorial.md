# How-to's / Tutorials 

## Dependencies

You are going to need OpenCV 2.4.9 and ROS (>= jade).
Simply install ```ros-jade-desktop-full``` (http://wiki.ros.org/jade/Installation/Ubuntu)


```bash
sudo apt-get install ros-jade-desktop-full qt5-default libqt5svg5-dev
```

## How to build the packages (devel branch)

Assuming you already installed ROS, you can simply follow these instruction to build the packages:
($CATKIN_WS = \<path-to-your-catkin-workspace\>)

```bash
cd $CATKIN_WS/src

git clone https://github.com/cogsys-tuebingen/csapex.git
cd csapex
cd plugins
git clone https://github.com/cogsys-tuebingen/csapex_core_plugins.git

cd ..
mkdir libs
cd libs
git clone https://github.com/cogsys-tuebingen/cslibs_vision.git
git clone https://github.com/cogsys-tuebingen/cslibs_threadpool.git
git clone https://github.com/cogsys-tuebingen/cslibs_laser_processing.git
git clone https://github.com/cogsys-tuebingen/cslibs_jcppsocket.git

cd $CATKIN_WS

source /opt/ros/jade/setup.bash
catkin_make
source devel/setup.bash
rosrun csapex csapex_node
```

You can also add the command 

```bash
source $CATKIN_WS/devel/setup.bash
```

to your `.bashrc`.


## How to add custom functionality 

The following tutorials show you how to create a custom package and should best be read in sequence.

[How to create a new module](./NewModule)

[How to create a new node](./NewNode)

[How to write a CorePlugin](./CorePlugin)

[How to add a new message type](./NewMessage)

[How to make a new message ROS-convertible](./RosConversion)