本文档说明 `alphago_slam/AlphaSlamStatus` 与 `alphago_slam/AlphaSlamStatusStamped` 两个 SLAM 状态相关消息。

## AlphaSlamStatus

`alphago_slam/AlphaSlamStatus` 用于描述 SLAM 模块当前的工作状态、设备健康状态以及地图相关信息。

### 模式定义

| 数值 | 名称 | 说明 |
| --- | --- | --- |
| 1 | mapping | 建图模式 |
| 2 | localizing | 定位模式 |
| 3 | relocalizing | 重定位模式 |

### 错误码定义

`error` 字段为错误码掩码，可由以下枚举值按位组合而成。

| 数值 | 枚举名 | 说明 |
| --- | --- | --- |
| `0x0000` | `SE_NONE` | 无错误 |
| `0x0001` | `SE_RANGE_SENSOR_LOST` | 测距传感器丢失 |
| `0x0002` | `SE_VISUAL_SENSOR_LOST` | 视觉传感器丢失 |
| `0x0004` | `SE_ROBOT_ODOM_LOST` | 机器人里程计丢失 |

### 告警码定义

`warning` 字段为告警码掩码，可由以下枚举值按位组合而成。

| 数值 | 枚举名 | 说明 |
| --- | --- | --- |
| `0x0000` | `SW_NONE` | 无告警 |
| `0x0001` | `SW_RANGE_TRACK_LOST` | 测距跟踪丢失 |
| `0x0002` | `SW_VISUAL_TRACK_LOST` | 视觉跟踪丢失 |
| `0x0004` | `SW_ODOM_UNRELIABLE` | 里程计不可靠 |
| `0x0008` | `SW_TAG_ESTIMATE_FAIL` | 标记估计失败 |
| `0x0010` | `SW_ROBOT_OUT_OF_MAP` | 机器人超出地图范围 |

### 字段说明

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| mode | int16 | 当前 SLAM 模式。根据消息注释，`1` 表示建图（mapping），`2` 表示定位（localizing）, `3` 表示重定位（relocalizing）。 |
| warning | int16 | SLAM 模块的告警状态码掩码，定义见上方“告警码定义”。单个数值可能同时包含多个告警位。 |
| error | int16 | SLAM 模块的错误状态码掩码，定义见上方“错误码定义”。单个数值可能同时包含多个错误位。 |
| device_error | int16[2] | 设备错误状态数组。根据注释，`device_error[0]` 对应测距设备（range device），`device_error[1]` 对应视觉设备（visual device）。 |
| confidence | float32 | SLAM 当前结果的置信度。通常可用于评估定位或建图结果的可靠程度。 |
| is_default_home | bool | 当前 Home 信息是否为默认值。`true` 表示默认 Home，`false` 表示已经设置或更新为非默认 Home。 |
| covered_data | int8[] | 机器人footprint覆盖的地图数据集合。 |
| unknown_scan_ratio | float32 | 未知区域扫描占比。该值越高，通常表示该位置仍有较多区域未被有效扫描或建图。 |
| costmap_area | float32 | 当前地图（costmap）的free面积。 |
| map_id | int64 | 当前地图 ID。可用于区分不同地图或地图版本。 |
| reserve_id | int64 | 预留字段或备用 ID。 |

## AlphaSlamStatusStamped

`alphago_slam/AlphaSlamStatusStamped` 是带时间戳的 SLAM 状态消息封装，用于在 ROS 系统中发布带有标准头信息的 `AlphaSlamStatus` 数据。

### 字段说明

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| header | std_msgs/Header | ROS 标准消息头，通常包含时间戳 `stamp` 和坐标系标识 `frame_id`，用于时序对齐与数据关联。 |
| status | alphago_slam/AlphaSlamStatus | 具体的 SLAM 状态内容，定义见本文上方 `AlphaSlamStatus` 一节。 |


## 查看消息

```powershell
rosmsg show alphago_slam/AlphaSlamStatus
rosmsg show alphago_slam/AlphaSlamStatusStamped
```
