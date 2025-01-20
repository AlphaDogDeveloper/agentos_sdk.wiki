#### Motion Control Parameters

You can set the following parameters by invoking `set_motion_params`:

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| user_mode | int32 | N/A | User mode, refer to [User Modes](#user-modes). |
| gait | int32 | N/A | Walking gait in [EXTREME mode](#user-modes), refer to [Motion Gaits](#motion-gaits). Affects all controllers simultaneously. |
| swing_traj_type | int32 | N/A | Swing leg trajectory type while walking, refer to [Swing Trajectory Types](#swing-trajectory-types) |
| ground_model | int32 | N/A | Ground model, refer to [Ground Models](#ground-models). |
| vx | float32 | m/s | Forward/backward movement speed. Positive is forward. |
| vy | float32 | m/s | Left/right movement speed. Positive is left. |
| wz | float32 | rad/s | Rotation speed. Positive is clockwise rotation around vertical axis (z-axis). |
| roll | float32 | rad | Body roll angle. |
| pitch | float32 | rad | Body pitch angle. |
| yaw | float32 | rad | Body yaw angle. |
| body_tilt_x | float32 | m | Forward/backward body offset distance. Positive is forward. |
| body_tilt_y | float32 | m | Left/right body offset distance. Positive is left. |
| body_height | float32 | m | Robot body height. Referenced from average height when all four feet touch ground. |
| foot_height | float32 | m | Foot lifting height during swing phase. |
| swing_duration | float32 | s | Leg swing period, determines step frequency combined with gait type. |
| friction | float32 | N/A | Friction coefficient between robot feet and ground. |
| scale_x | float32 | N/A | Support surface scaling ratio in x direction (robot front/back). Default is 1 (no scaling). |
| scale_y | float32 | N/A | Support surface scaling ratio in y direction (robot left/right). Default is 1 (no scaling). |
| free_leg | int32 | N/A | Free leg index when recording custom actions. |
| swaying_duration | float32 | s | Swaying period when robot performs left/right swaying motion. |
| jump_distance | float32 | m | Forward jump distance. |
| jump_angle | float32 | rad | Jump rotation angle. |
| decelerate_time | float32 | s | Time to start deceleration after receiving last ROS velocity command. Unit is seconds. |
| decelerate_duration | float32 | s | Duration to gradually reduce velocity to zero when no ROS velocity commands are received. Unit is seconds. |
| velocity_decay | float32 | N/A | Command velocity decay ratio. Affects all controllers simultaneously. |
| collision_protect | int32 | N/A | Collision protection enabled (1) or disabled (0). |

#### User Modes

| ID | Name | Description |
| --- | --- | --- |
| 1 | EXTREME | Extreme mode. Manual control, extreme performance. |
| 2 | KIDS | Kids mode. Vision-assisted movement, safe and slow. |
| 3 | NORMAL | Normal mode. Vision-assisted automatic gait switching. |
| 4 | DANCE | Dance mode. Performs dance movements. |
| 5 | QUIET | Quiet mode. Vision-assisted movement, relatively slow. |
| 6 | MUTE | Mute mode. Static gait movement. Very slow. |
| 7 | LONG_ENDURANCE | Long endurance mode. Only for use on flat surfaces. |

#### Motion Gaits

| ID | Name | Description |
| --- | --- | --- |
| 0 | TROTTING | Diagonal gait. Good stability, moderate speed. |
| 1 | TROTRUNNING | Diagonal running gait. Fastest speed. |
| 2 | TROTWALKING | Slow diagonal walking gait. Slower speed. |
| 3 | FREETROTTING | Free diagonal gait. Automatically adjusts gait based on speed, including balanced standing. Combines stability and speed. |
| 4 | STANDING | Balanced standing. Stands in place maintaining balance. |
| 5 | BOUNDING | Jumping run gait. Front and back leg pairs alternate, body naturally pitches. |
| 6 | PACING | Pacing gait. Left and right leg pairs alternate, body naturally leans sideways. |
| 7 | PRONKING | Jumping gait. All four legs swing and land together. Body jumps up and down. |
| 8 | WALKING | Walking gait. Follows conventional quadruped walking leg sequence. |
| 9 | GALLOPING | Galloping gait. Similar to horse running leg sequence. |
| 10 | BRISKTROTWALKING | Slightly faster diagonal gait than TROTWALKING. |
| 11 | STATICWALKING | Quasi-static slow walking. |
| 12 | BRISKWALKING | Quasi-static race walking. |
| 13 | FASTWALKING | Quasi-static fast walking. |
| 14 | FREEWALKING | Free quasi-static walking gait. Automatically adjusts gait based on speed commands. |
| 15 | FREESTATIC | Free static gait. Maintains static stability while moving. Adjusts swing period based on speed. |

#### Swing Trajectory Types
| ID | Name | Description |
| --- | --- | --- |
| 0 | Efficient | Energy-efficient swing trajectory type. |
| 1 | General | General-purpose swing trajectory type, suitable for most scenarios. |
| 2 | Avoid obstacle | Better suited for crossing obstacles and climbing stairs. |
| 3 | Elegant | A more elegant-looking swing trajectory. |
| 4 | Compliant | A swing trajectory that avoids hip joint rotation. |

#### Ground Models
| ID | Name | Description |
| --- | --- | --- |
| 0 | HORIZEN | Maintains horizontal body position, i.e., Roll and Pitch angles at 0. |
| 1 | OBSTACLE | Body posture adapts to terrain slope. |
| 2 | STAIRS | Suitable for climbing stairs. |
| 3 | SLOPE | Sloped terrain. |
| 4 | COMMON | General terrain. |

#### Motion Control Modes

| ID | Name | Description |
| --- | --- | --- |
| 0 | OFF | Robot stops working, in standby state. |
| 1 | LIEDOWN | Stands and slowly lies down. |
| 2 | RECOVERY_STAND | Recovers and stands from a flipped state. |
| 3 | LOCOMOTION | Movement. |

#### EStop States

| Value | Description |
| --- | --- |
| 0 | Normal state. |
| 1 | User-initiated stop. |
| 2 | Automatic stop due to actuator-related faults. |
| 4 | Stop due to other faults, e.g., body rollover. |
| 8 | Protection state due to [errors](#error-codes) or certain [warnings](#warning-codes). Robot will automatically lie down and stop. Users can exit this protection state through active EStop. |

#### Error Codes

| Value | Description |
| --- | --- |
| 0x0000 | No error. |
| 0x0001 | Invalid parameter configuration. |
| 0x0002 | SBUS receiver initialization failed. |
| 0x0004 | IMU initialization failed. |
| 0x0008 | SPI initialization failed. |
| 0x0010 | Ethercat initialization failed. |
| 0x0020 | SBUS receiver disconnected. |
| 0x0040 | IMU disconnected. |
| 0x0080 | SPI communication lost. |
| 0x0100 | Ethercat disconnected. |
| 0x0200 | Actuator offline. |
| 0x0800 | Actuator error. |
| 0x1000 | Battery protection. |

#### Warning Codes

| Value | Description |
| --- | --- |
| 0x00000000 | No warning. |
| 0x00000001 | BMS initialization failed. |
| 0x00000002 | No BMS. |
| 0x00000004 | Unknown BMS type. |
| 0x00000008 | Failed to read SBUS data. |
| 0x00000010 | Failed to read IMU data. |
| 0x00000020 | Failed to read SPI data. |
| 0x00000040 | Failed to read Ethercat data. |
| 0x00000080 | Invalid SPI data. |
| 0x00000100 | Actuator overheating. |
| 0x00000200 | Current too high. |
| 0x00000400 | Movement too aggressive. |
| 0x00000800 | Actuator warning. |
| 0x00001000 | Body flipped upside down. |
| 0x00002000 | Unable to stand. |
| 0x00004000 | Actuator zero-position check timeout. |
| 0x00008000 | Actuator approaching overheat. |
| 0x00010000 | Low battery. |
| 0x00020000 | Remote controller disconnected. |
| 0x00040000 | Actuator warning, needs rest before continued use. |
| 0x00080000 | Body collision detected. Speed commands toward collision direction will be limited, requiring reverse direction (including 0) commands to remove limitation. |
| 0x00100000 | Imminent collision. Command speeds may be limited. |

#### Controller Types

| Field | Type | Description |
| --- | --- | --- |
| 1 | SBUS | SBUS controller, can control main actions, speed, body height, and most functions. |
| 2 | ROS/WIFI | ROS controller or Wifi controller. Has complete control functionality. |
| 3 | LEASH | Just a leash. Can control speed, including turning, and can make robot lie down by pressing. |

