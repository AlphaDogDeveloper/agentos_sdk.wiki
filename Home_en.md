
Welcome to the agentos_sdk wiki!

This document will guide you through compiling and using agentos_sdk.

### Compilation and Installation

**1. Computer (Host) Operating System Requirements**

- Ubuntu 20.04
- [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)

**2. Download and Compile**

```bash
source /opt/ros/noetic/setup.bash
mkdir -p agent_ws/src
cd agent_ws
git clone https://github.com/AlphaDogDeveloper/agentos_sdk.git src/
catkin build
source devel/setup.bash 
```

### Getting Started

**1. Connect to the Robot’s WiFi**

Open the "Weilan Robot Dog" App, go to the "Pet" page, select "General" from the menu in the top right corner, and then click on "Wi-Fi & Security" to get the WiFi name and password for the robot dog. Connect your computer (host) to this WiFi.

**2. Configure ROS Environment Variables**

```bash
ifconfig
# Check the wireless IP address, for example: 10.10.10.132

export ROS_MASTER_URI=http://10.10.10.10:11311
export ROS_HOSTNAME=<Wireless IP>
# Replace <Wireless IP> with the actual IP address, for example: export ROS_HOSTNAME=10.10.10.132
```

**3. Test**

- Get the current motion control state of the robot dog

```bash
rostopic echo /alphadog_node/dog_ctrl_state
```

- Invoke the `do_action` skill to make the robot dog stand

```bash
rosrun actionlib_tools axclient.py /agent_skill/do_action/execute agent_msgs/ExecuteAction
```

Goal content is as follows:

> invoker: 'test_skill'<br>invoke_priority: 15<br>hold_time: 3.0<br>args: '{"action_id": 4}'

If the above interface call is successful, it indicates that the computer (host) can communicate with the robot dog, and you can proceed with the next development steps.

For advanced information: [Skill Invocation and Control Interface](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Skill_Invocation_and_Control)、[Skill List and Usage](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Skill_List_and_Usage)