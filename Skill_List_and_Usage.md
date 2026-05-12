#### Skill Classification

- **Basic Skill**: Primitive skills. These are simple abstractions of low-level hardware capabilities such as sensors and actuators. They can only be invoked and do not invoke other skills.

- **Cognitive Skill**: Cognitive skills. These perform high-level analysis of perceived information such as sensor data and store the results in the WorldModel. They cannot be invoked and do not invoke other skills.

- **Application Skill**: Composite skills. These are complex skills that are implemented by invoking Basic Skills and other Application Skills, as well as using the WorldModel. They can be invoked by other skills and can also invoke Basic Skills and other Application Skills.

- **Role Skill**: Interactive skills. These involve complex interactions by invoking Application Skills and Basic Skills and using the WorldModel. They cannot be invoked.

#### Basic Skills

- [alphadog](#alphadog): Basic data information of the robot dog, including battery level, odometry, motion control status, and more.
- [object_model](#object_model): Maintains the world-model object map and provides object pose and availability queries.
- [do_action](#do_action): Executes native actions such as standing, lying down, (preparing to) move, dancing, and other actions.
- [set_motion_params](#set_motion_params): Sets motion parameters, such as movement speed, leg lift height, and gait during movement.
- [set_volume](#set_volume): Sets the speaker volume.
- [set_fan](#set_fan): Controls the internal fan of the robot dog, including turning it on/off and adjusting its intensity, mainly used for cooling the battery.
- [set_screen](#set_screen): Adjusts screen brightness.
- [camera](#camera): Publishes camera data.
- [tof](#tof): Publishes TOF sensor data.
- [lidar](#lidar): Publishes lidar data.

......

#### Cognitive Skills

- [touch_detect](#touch_detect): Publishes touch events.
- [slam](#slam): Localization and mapping, publishes localization and obstacle map data.
- [vision](#vision): Provides various visual capabilities for understanding the environment.
- [voice](#voice): Voice recognition skill, supporting both Chinese and English recognition.

......

#### Application Skills

- [self_charging](#self_charging): Automatic charging.
- [do_nav](#do_nav): Navigation skill, combines localization and mapping information from slam for navigation.
- [do_dog_behavior](#do_dog_behavior): A series of biomimetic behaviors that integrate actions, expressions, and sounds.
- [set_walking_style](#set_walking_style): Sets the walking style.

......

#### Role Skills

- [simple_interact](#simple_interact): Reflexive simple interaction capabilities, including touch responses, blinking, and charging prompts.
- [immune_system](#immune_system): Immune system functionalities, including automatic cooling (fan control), response to environmental temperature and humidity, and automatic shutdown when battery is critically low.
- [voice_interaction](#voice_interaction): Voice interaction, including chatting, action commands, and music playback.
- [visual_interaction](#visual_interaction): Visual behavior interaction, reacting to seeing the owner or strangers.
- [auto_routine](#auto_routine): Daily autonomous behaviors.

......

#### Skill Details

##### alphadog

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /alphadog_node/robot_ready | Retrieves whether the robot dog is in a ready state and the timestamp | [ros_alphadog/RobotReady](#ros_alphadogrobotready) |
| /alphadog_node/boot_up_state | Retrieves the boot-up status | [ros_alphadog/BootUpState](#ros_alphadogbootupstate) |
| /alphadog_node/battery_state | Retrieves the battery status | [sensor_msgs/BatteryState](http://docs.ros.org/en/api/sensor_msgs/html/msg/BatteryState.html) |
| /alphadog_node/body_status | Retrieves the body status of the robot dog | [ros_alphadog/BodyStatusStamped](#ros_alphadogbodystatusstamped) |
| /alphadog_node/robot_ctrl_status | Retrieves all status information related to the robot dog's motion control | [ros_alphadog/RobotCtrlStatusStamped](#ros_alphadogrobotctrlstatusstamped) |
| /alphadog_node/dog_ctrl_state | Retrieves the current control status of the robot dog | [ros_alphadog/DogCtrlStateStamped](#ros_alphadogdogctrlstatestamped) |
| /alphadog_node/joint_states | Retrieves the status information of all joints | [sensor_msgs/JointState](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/JointState.html) |

###### ros_alphadog/RobotReady

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| ready | bool | - | Indicates whether the robot dog is ready |
| stamp | time | - | ROS timestamp when the robot dog entered the ready state |

###### ros_alphadog/BootUpState

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| start | bool | N/A | Indicates whether the startup has begun |
| finish | bool | N/A | Indicates whether the startup is complete |
| progress | float32 | N/A | Current startup progress, range from 0.0 to 1.0 |
| start_time | time | N/A | System time when the startup began |
| finish_time | time | N/A | System time when the startup was completed |

###### ros_alphadog/BodyStatusStamped

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| header | std_msgs/Header | N/A | header |
| status | [ros_alphadog/BodyStatus](#ros_alphadogbodystatus) | N/A | the body status of the robot dog |

###### ros_alphadog/BodyStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| x | float32 | m | x-coordinate of the robot dog's body center relative to the initial position |
| y | float32 | m | y-coordinate of the robot dog's body center relative to the initial position |
| z | float32 | m | Height of the robot dog's body center above the ground (average height of the feet) |
| roll | float32 | rad | Roll angle of the robot dog's body |
| pitch | float32 | rad | Pitch angle of the robot dog's body |
| yaw | float32 | rad | Yaw angle of the robot dog's body relative to the initial orientation |
| vx | float32 | m/s | Forward speed |
| vy | float32 | m/s | Lateral speed (positive to the left) |
| vz | float32 | m/s | Vertical speed (positive upwards) |
| wx | float32 | rad/s | Roll angular velocity of the robot dog's body |
| wy | float32 | rad/s | Pitch angular velocity of the robot dog's body |
| wz | float32 | rad/s | Yaw angular velocity of the robot dog's body |
| ax | float32 | m/(s^2) | Forward acceleration |
| ay | float32 | m/(s^2) | Lateral acceleration |
| az | float32 | m/(s^2) | Vertical acceleration |

##### ros_alphadog/FootStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| x | float32 | m | x-coordinate of the foot relative to the initial position of the robot dog |
| y | float32 | m | y-coordinate of the foot relative to the initial position of the robot dog |
| z | float32 | m | Height of the robot dog body center from the ground (average height of the foot center) |
| vx | float32 | m/s | Velocity of the foot in the x-direction |
| vy | float32 | m/s | Velocity of the foot in the y-direction |
| vz | float32 | m/s | Velocity of the foot in the vertical direction |
| contact | float32 | N/A | Probability of contact between the foot and the ground or other objects, ranging from [0.0, 1.0] |
| ext_force_x | float32 | N | Estimated external force acting on the foot in the x-direction |
| ext_force_y | float32 | N | Estimated external force acting on the foot in the y-direction |
| ext_force_z | float32 | N | Estimated external force acting on the foot in the vertical direction |

##### ros_alphadog/JointStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| q | float32 | rad | Joint angle position |
| qd | float32 | rad/s | Joint angular velocity |
| tau | float32 | N·m | Joint torque |
| kp | float32 | N·m/rad | Joint position gain |
| kd | float32 | N·m/(rad/s) | Joint velocity gain |
| alarm | int32 | N/A | Joint alarm, 0 indicates normal |
| temperature | int32 | centigrade | Joint temperature |
| status | int8 | N/A | Joint status code, 0 indicates disconnection, 1 indicates normal |

###### ros_alphadog/LegStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| foot | [ros_alphadog/FootStatus](#ros_alphadogfootstatus) | N/A | Status information of the foot at the end of this leg |
| joints | [ros_alphadog/JointStatus](#ros_alphadogjointstatus)[] | N/A | Status information of each joint in this leg, with the order being [hip joint, thigh joint, calf joint] |

###### ros_alphadog/RobotStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| body | [ros_alphadog/BodyStatus](#ros_alphadogbodystatus) | N/A | Status information of the robot dog body |
| legs | [ros_alphadog/LegStatus](#ros_alphadoglegstatus)[] | N/A | Status information of each leg of the robot dog |
| estop | int32 | N/A | Emergency stop states, refer to  [EStop States](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#estop-states) |
| current | float32 | A | Estimated input current |

###### ros_alphadog/RobotCtrlStatusStamped

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| header | std_msgs/Header | N/A | header |
| status | [ros_alphadog/RobotCtrlStatus](#ros_alphadogrobotctrlstatus) | N/A | all status information related to the robot dog's motion control |

###### ros_alphadog/RobotCtrlStatus

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| current_status | [ros_alphadog/RobotStatus](#ros_alphadogrobotstatus) | N/A | The current status of the robot dog |
| desired_status | [ros_alphadog/RobotStatus](#ros_alphadogrobotstatus) | N/A | The expected target status of the robot dog |
| error | uint64 | N/A | A mask composed of [error codes](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#error-codes) |
| warning | uint64 | N/A | A mask composed of [warning codes](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#warning-codes) |

###### ros_alphadog/DogCtrlStateStamped

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| header | std_msgs/Header | N/A | header |
| state | [ros_alphadog/DogCtrlState](#ros_alphadogdogctrlstate) | N/A | the current control status of the robot dog |

###### ros_alphadog/DogCtrlState

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| error | uint64 | N/A | A mask composed of [error codes](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#error-codes) |
| warning | uint64 | N/A | A mask composed of [warning codes](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#warning-codes) |
| estop | int32 | N/A | A mask composed of [EStop status](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#estop-states) |
| user_mode | int32 | N/A | [User Mode](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#user-modes) |
| controller_type | int32 | N/A | [Controller Type](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#controller-types) |
| action | int32 | N/A | [Action ID](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Action_List) |
| motion_mode | int32 | N/A | [The mode of motion control](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#motion-control-modes) |
| velocity_controller | int32 | N/A | Controller type for speed control |
| gait | int32 | N/A | [gait](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters#motion-gaits) |
| standing | bool | N/A | Whether the robot dog is currently in a four-legged standing position |


[&uarr;Go Back](#basic-skills)

##### object_model

The `object_model` skill maintains the robot's world-model object map. It records fixed landmarks such as the charging pile or pet world, and exposes query/update APIs for other skills.

Published Services

| Service | Purpose | Service Definition |
| --- | --- | --- |
| /world_model/object_model/get_object_pose | Get the estimated pose of an object by object ID | [agent_msgs/GetObjectPose](#agent_msgsgetobjectpose) |

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /world_model/object_model/charging_pose | Estimated charging pose published by the object model | [geometry_msgs/PoseStamped](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/PoseStamped.html) |
| /world_model/object_model/available_objects | Object IDs whose pose estimate is currently available | [agent_msgs/Int64Array](#agent_msgsint64array) |

###### agent_msgs/GetObjectPose

Request

| Field | Type | Description |
| --- | --- | --- |
| id | int64 | Object ID to query. Common IDs include `DEFAULT_HOME = -1`, `CHARGING_PILE = 0`, and `PET_WORLD = 1`. |

Response

| Field | Type | Description |
| --- | --- | --- |
| cluster_id | int64 | Selected cluster ID for the returned object pose. `-1` means the object exists but no valid cluster is available. |
| object_id | int64 | Actual object ID used in the response. When querying `CHARGING_PILE`, the implementation may return `PET_WORLD` if that estimate is preferred. |
| object_pose | [geometry_msgs/PoseStamped](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/PoseStamped.html) | Estimated object pose in the `map` frame |
| result | int64 | Query result. Non-zero means success, `0` means failure |

###### agent_msgs/Int64Array

| Field | Type | Description |
| --- | --- | --- |
| values | int64[] | List of object IDs |

**Tips**:

- `get_object_pose` returns poses in the `map` frame.
- `available_objects` is latched/transient topics, so new subscribers can receive the latest published state immediately.
- Object IDs are defined in `agent_msgs/public_params.h`. Frequently used IDs are `DEFAULT_HOME = -1`, `CHARGING_PILE = 0`, `PET_WORLD = 1`.

[&uarr;Go Back](#basic-skills)

##### camera

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /alpha_livestream/grabber/image/compressed | The image captured by the camera | [sensor_msgs/CompressedImage](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CompressedImage.html) |
| /alpha_camera/uvc_camera/camera_info | Camera parameters | [sensor_msgs/CameraInfo](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CameraInfo.html) |

[&uarr;Go Back](#basic-skills)

##### tof

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /tof_sensor/tof_left | ToF data on the left side of the chin (single point) | [sensor_msgs/LaserScan](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/LaserScan.html) |
| /tof_sensor/tof_right | ToF data on the right side of the chin (single point) | [sensor_msgs/LaserScan](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/LaserScan.html) |
| /tof_sensor/tof_mid | ToF data on the forehead (single point) | [sensor_msgs/LaserScan](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/LaserScan.html) |


[&uarr;Go Back](#basic-skills)

##### lidar

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /lidar_node/scan2 | lidar data(absolute angle) | [agent_msgs/LaserScan2](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/LaserScan.html) |
| /lidar_node/point_cloud | lidar data(point cloud) | [sensor_msgs/PointCloud](http://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/PointCloud.html) |

[&uarr;Go Back](#basic-skills)

##### do_action

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| action_id | int | 1 | Action ID. See [Action List](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Action_List) for details |

**Note**: To get the robot dog's supported actions: `rostopic echo /agent_skill/do_action/ext_actions`

Example for lie down: 

```json
{"action_id": 2}
```

stand up: 

```json
{"action_id": 4}
```

[&uarr;Go Back](#basic-skills)

##### set_motion_params

Configurable parameters reference: [Motion Control Parameters](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/Motion_Control_Parameters)

Example: The robot dog walks with a speed of 0.1 m/s and an angular velocity of 0.2 rad/s:

```json
{"vx": 0.1, "wz": 0.2}
```

[&uarr;Go Back](#basic-skills)

##### set_volume

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| volume | float | 0.3 | The volume range is [0.0, 1.0]. Setting 0.0 mutes the sound, while setting 1.0 sets the maximum volume. |

Example: Set the volume to 0.9:

```json
{"volume": 0.9}
```

[&uarr;Go Back](#basic-skills)

##### set_fan

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| enable | int | 1 | 0: Turn off, 1: Turn on |
| duty_cycle | float | 0.5 | Fan speed, range [0.0, 1.0] |

Example: Turn on the fan with a speed of 50%:
```json
{"enable": 1, "duty_cycle": 0.5}
```

Adjust the speed to 100%:
```json
{"duty_cycle": 1.0}
```

Turn off the fan:
```json
{"enable": 0}
```

[&uarr;Go Back](#basic-skills)

##### set_screen

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| backlight | int | 1 | Whether to turn on the backlight: 0 for off, 1 for on |
| brightness | float | 0.3 | Screen brightness |

Example: Turn on the backlight and set brightness to 0.8:

```json
{"backlight": 1, "brightness": 0.8}
```

[&uarr;Go Back](#basic-skills)

##### touch_detect

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /agent_skill/touch_detect/touch | Touch events | [std_msgs/Int32](http://docs.ros.org/en/noetic/api/std_msgs/html/msg/Int32.html) |

Event Definition

|Value|	Description|
|---|---|
|1	| Chin is touched |
|2	| Chin switched from touched to untouched |
|3	| Back of the head is touched |
|4	| Back of the head switched from touched to untouched |

##### slam

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /alphago_slam/cost_map | Global map | [nav_msgs/OccupancyGrid](https://docs.ros.org/en/noetic/api/nav_msgs/html/msg/OccupancyGrid.html) |
| /alphago_slam/slam_odom | Odometry | [nav_msgs/Odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) |

[&uarr;Go Back](#basic-skills)

##### vision

Skill Features

- Face
  - Face detection
  - Face pose estimation (6DoF)
  - Face recognition
  - Face enrollment (requires specific size, clarity, and angle conditions)
- Person
  - Person tracking
  - Person position estimation (3DoF)
  - Person ReID (Re-Identification)
- Event Management
  - Registering a new person (RegisterNewPerson)
  - Person appears (PersonAppear)
  - Person disappears (PersonDisappear)

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /agent_skill/vision/persons | Person recognition | [agent_msgs/PersonStamped](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/msg/PersonInfoStamped.msg) |
| /agent_msgs/event/vision | Vision events | [agent_msgs/Event](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/msg/Event.msg) |

Person Message Definition

| Field | Type | Description |
| -------------- | -------------- |-------------- |
| track_id | int64 | Person tracking ID |
| id | int64 | Person ID, negative for strangers, positive for familiar persons |
| name | string | Not currently available |
| id_confidence | float32 | Not currently available |
| is_face_visible | bool | Whether a face is detected |
| face_box | [agent_msgs/Box](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/msg/Box.msg) | Bounding box for the face |
| head_pose | [geometry_msgs/Pose](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html) | Pose of the face in the world coordinate system |
| is_body_visible | bool | Whether a body is detected |
| body_box | [agent_msgs/Box](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/msg/Box.msg) | Bounding box for the body |
| body_pose | [geometry_msgs/Pose](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/Pose.html) | Position of the body in the world coordinate system |
| velocity | [geometry_msgs/Vector3](http://docs.ros.org/en/melodic/api/geometry_msgs/html/msg/Vector3.html) | Movement velocity of the person |

**Tips**:

- Initially, all detected persons are considered strangers.
- When a face is close to the camera, well-angled, and the image is clear, the system will register the face and assign a positive ID to the person. At the same time, it will also register the body features.
- For each newly detected person, the system attempts both face recognition and ReID (Re-Identification). If face recognition matches or body feature recognition matches, the person’s ID is set to the ID assigned during face registration.

Vision Event Definition

| Event Name | Fields | Description |
| -------------- | -------------- |-------------- |
| PersonAppear | person_id: int64<br>latest_appear_time: int64 | A known person appears |
| PersonDisappear | person_id: int64<br>showup_time: int64 | A known person disappears |
| RegisterNewPerson | person_id: int64 | A new person is registered |

[&uarr;Go Back](#basic-skills)

##### voice

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| type | string | tts | "tts" for text-to-speech or "stt" for speech-to-text |
| text | string | hello | If using text-to-speech, this parameter is required |

Example，TTS: 

```json
{
  "type":"tts",
  "text":"Hello, I'm BabyAlpha, Let's play together!"
}
```

ASR: 

```json
{
  "type":"stt"
}
```

[&uarr;Go Back](#basic-skills)

##### self_charging

The self-charging skill allows the robot dog to autonomously charge itself. This skill requires no parameters to be invoked, but it must be invoked when the robot dog is facing the charging station.

[&uarr;Go Back](#basic-skills)

##### do_nav

Navigation skill using SLAM-based localization and mapping.

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| goal | geometry_msgs/PoseStamped | - | Global target pose |
| xy_goal_tolerance | float | - | Position tolerance, default is 0.5 m |
| yaw_goal_tolerance | float | - | Orientation tolerance, default is 1 radian |
| max_vel | json | - | Speed limits. If not specified, the default limits are {"max_vx": 0.35, "max_vy": 0.12, "max_wz": 1.5} |

Example, navigate to position (1.0, 0.0) on the map:

```json
{
  "goal": {
    "header": {
      "seq": 0,
      "stamp": {
        "secs": 1548893288,
        "nsecs": 792883108
      },
      "frame_id": "map"
    },
    "pose": {
      "position": {
        "x": 1.0,
        "y": 0.0,
        "z": 0.0
      },
      "orientation": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0,
        "w": 1.0
      }
    }
  },
  "xy_goal_tolerance": 0.1,
  "yaw_goal_tolerance": 0.5,
  "max_vx": 0.35,
  "max_vy": 0.12,
  "max_wz": 3.15
}
```

Published Topics

| Topic | Purpose | Message Definition |
| --- | --- | --- |
| /agent_skill/do_nav/velocity_decay | Get the current navigation velocity decay level | std_msgs::Float32 |

Published Services

| Service | Purpose | Service Definition |
| --- | --- | --- |
| /agent_skill/do_nav/set_velocity_decay | Set the navigation velocity decay level, for example `rosservice call /agent_skill/do_nav/set_velocity_decay "{data: 1.0}"` | agent_msgs::SetFloat32 |

**Note**: A navigation velocity decay level of 1.0 means no speed reduction. The default level is 0.5. Setting it below 0.5 is not recommended because navigation may be too slow.

[&uarr;Go Back](#basic-skills)

##### do_dog_behavior

Make the robot dog perform a predefined behavior.

execute args

| Field | Type | Example | Description |
| -------------- | -------------- | -------------- |-------------- |
| behavior | string | shake_self | Name of the behavior. Refer to the [behavior list](https://github.com/AlphaDogDeveloper/agentos_sdk/wikis/behavior_list) |

**Note**: To get the robot dog's supported behaviors: `rostopic echo /agent_skill/do_dog_behavior/dog_behaviors`

Example, make the dog shake itself：

```json
{"behavior": "shake_self"}
```

[&uarr;Go Back](#basic-skills)

##### set_walking_style

execute args

| Field | Type | Description |
| --- | --- | --- |
| emotion | string | Type of walking style |
| intensity | float | Style intensity. Range [0.0, 1.0], default is 1.0 |

Style List:

| Name | Description | Name | Description |
| --- | --- | --- | --- |
| Base | Basic style | Bored | - |
| Curious | - | Excitement | - |
| Distress | - | Contentment | - |
| Fear | - | Anger | - |
| Joy | - | Shyness | - |
| Affection | - | Escape | (Used for) Escape |
| Outdoor | - | - | - |

[&uarr;Go Back](#basic-skills)










