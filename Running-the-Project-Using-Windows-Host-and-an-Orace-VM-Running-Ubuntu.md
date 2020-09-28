The process of running the project of runnig this environemt combination comes from the authors of the ROS# repository. Therefore, the steps will reference their tutorial as it is the most relevan guide. This tutorial assumes Windows 10 as the host's OS, and Ubuntu 20.04. as the VM's OS. To set everything up, please follow these steps:

1. Install [Unity](https://store.unity.com/) version 2019.4.3f1 on the Host.

2. Install and set up the Virtual Machine as described in [this tutorial](https://github.com/siemens/ros-sharp/wiki/User_Inst_UbuntuOnOracleVM).

3. Clone the [Simulator](https://github.com/alexandar1000/MayFlower-Simulator) repository to the Host, and the [Robot System](https://github.com/alexandar1000/MayFlower-RobotSystem) and [Web Portal](https://github.com/alexandar1000/MayFlower-WebPortal) repository to the VM. The latter two should be in same folder so that they are on the same level in the File System.

4. Set up the the RobotSystem component within the VM (all the subpoints under 4 should be done in the VM):
   1. Install ROS Noetic by following the [installation instructions](https://wiki.ros.org/noetic/Installation)
   2. Open the terminal and move into the `MayFlower-RobotSystem` repository, and then into the `catkin_ws` folder
   3. Install the needed tools:
      1. ROS tools:
      ```
      apt-get update && apt-get install --no-install-recommends -y \
         build-essential \
         python3-rosdep \
         python3-rosinstall
      ```
      2. rosbridge tools are needed only for the dependencies. As the packaged version is not compatible with Python3 yet, the actual rospridge to be used needs to be build from source which is pre-included within the RobotSystem repository:
      ```
      apt-get update && apt-get install -y\
         ros-noetic-rosauth \
         ros-noetic-rosbridge-server
      ```
      3. remove rosbridge after its dependencies have been installed (and keep the dependencies):
      ```
      sudo apt-get remove ros-noetic-rosbridge-server
      ```
      4. initialise rosdep and update it:
      ```
      rosdep init && \
         rosdep update --rosdistro noetic
      ```
   4. Open the terminal and navigate to the `catkin_ws` directory and build teh broject using the `catkin_make` command

   5. Open two new other terminals and source both the underlay and overlay workspace in both of them
      ```
      source catkin_ws/devel/setup.bash
      ```
      1. In one terminal run the `rosbridge_server` by running the helper script `run_rosbridge.sh`, or by running the command: 
         ```
         roslaunch rosbridge_server rosbridge_websocket.launch
         ``` 
      2. In the other terminal run the example ROS publisher script `talker.py` by running 
         ```
         rosrun examle_package talker.py
         ```

5. Set up the Simulator component on the Host (all the subpoints under 5 should be done in the Host system):
   1. Open the cloned project in Unity
   2. In the Unity menu, go to `Edit` > `Project Settings` > `Player`.

      In the Inspector pane, look under `Other Settings` > `Configuration`.

      Set `API Compatability Level*` to `.Net 4.x Equivalent`.

   3. In the Hierarchy view select a GameObject and make sure taht the `RosConnector` and `TestScript` are attached to it.
      1. Under the former, set the Serializer to `Microsoft`, and the Protocol accroding to the advice given by the [ROS#](https://github.com/siemens/ros-sharp) project depending on the operating system on which you run Unity (Found under the Platform Compatability Overview section on their [Wiki](https://github.com/siemens/ros-sharp/wiki/Dev_Protocols#3-websocketuwpprotocol)).
      2. Under the former, make sure that the Ros Bridge Server Url is set to `ws://localhost:9090`
      3. Under the latter, set the topic to `/chatter`
   4. Press Play and you should see the counter under the `Test Script`, within the Inspector view, incrementing

6. Set up the Web Platform component:
   1. The Web Platform component has not been set up yet.

7. Your environment has been set and is now operational.