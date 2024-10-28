This document describes how to invoke and control the skills of the BabyAlpha.

## Skill Invocation Interface

The skill invocation interface is implemented through a ROS action interface. The naming convention for the action interface is `/agent_skill/<skill name>/execute`, and the message type is [agent_msgs/ExecuteAction](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/action/Execute.action).

**1. Message Definition**

Goal

| Field            | Type          | Example       | Description                                           |
| ---------------- | ------------- | ------------- | ----------------------------------------------------- |
| invoker          | string        | test          | The name of the invoker; cannot be empty.             |
| invoke_priority  | int32         | 25            | The priority of the invocation; the **smaller** the number, the **higher** the priority. High-priority invocations can interrupt low-priority ones. A value of 25 represents high priority, 75 represents low priority. The priority should not be lower than 1. |
| hold_time        | float32       | 1.0           | The hold time of the invocation in seconds. During the hold time, other invocations with a lower priority will be rejected. |
| args             | string        | {"action_id":2} | Parameters required by the skill being invoked, in JSON format. |

Result

| Field    | Type   | Example                                               | Description                                                                                     |
| -------- | ------ | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| result   | uint32 | 3                                                     | 0: undefined<br>1: succeed<br>2: canceled<br>3: failed<br>4: rejected                            |
| response | string | Missing parameter 'action_id' with type of 'int'.      | Usually the reason for invocation failure or the result returned upon successful execution.      |

Feedback

| Field     | Type    | Example                                 | Description                           |
| --------- | ------- | --------------------------------------- | ------------------------------------- |
| progress  | float32 | 1.0                                     | Execution progress, range [0.0, 1.0]  |
| state     | string  | Load configure for action ID 20737.      | Description of the execution state    |

**2. Usage Example**

Reference: [agentos_examples](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agentos_examples)


## Skill Control Interface

The skill control interface is also implemented through a ROS action interface. The naming convention for the action interface is `/agent_skill/<skill name>/control`, and the message type is [agent_msgs/ControlAction](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/action/Control.action).


**1. Message Definition**

Goal

| Field   | Type   | Example | Description                                                                                              |
| ------- | ------ | ------- | -------------------------------------------------------------------------------------------------------- |
| command | uint32 | 1       | 0: Stop skill and release resources<br>1: Start skill and reinitialize<br>2: Pause skill and stop accepting new execute requests<br>3: Resume and cancel pause state<br>4: Preempt (not supported yet)<br>5: Permanently stop, the robot remains stopped even after a reboot<br>6: Permanently start, the robot will automatically start after a reboot |

Result

| Field   | Type   | Example | Description                             |
| ------- | ------ | ------- | --------------------------------------- |
| result  | uint32 | 1       | 0: undefined; 1: succeed; 2: failed     |

Feedback

| Field    | Type    | Example | Description                  |
| -------- | ------- | ------- | ---------------------------- |
| progress | float32 | 0.1     | Value range [0.0, 1.0]       |


**2. Usage Example**

Reference: [agentos_examples](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agentos_examples)


## Skill Status Information

**1. Skill Control Status**

The control status of a skill can be obtained by subscribing to the topic message. The topic name convention is: `/agent_skill/<skill name>/control_status`, and the message type is [std_msgs/Int32](http://docs.ros.org/en/noetic/api/std_msgs/html/msg/Int32.html).

Data Definition:

| Value | Name     | Description                           |
| ----- | -------- | ------------------------------------- |
| -1    | INVALID  | Invalid skill                         |
| 0     | READY    | Skill initialization complete         |
| 1     | STARTING | Skill is starting, requesting system resources |
| 2     | STARTED  | Start complete; the skill is now invokable |
| 3     | PAUSED   | Skill is paused; invoking this skill will be rejected |
| 4     | STOPPING | Skill is stopping                     |
| 5     | STOPPED  | Skill has stopped; resources have been released, invoking this skill will be rejected |


**2. Skill Execution Status**

The execution status of a skill can be obtained by subscribing to the topic message. The topic name convention is: `/agent_skill/<skill name>/execute_status`, and the message type is [agent_msgs/ExecuteStatus](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/msg/ExecuteStatus.msg).

Message Definition:

| Field            | Type   | Example                  | Description                                     |
| ---------------- | ------ | ------------------------ | ----------------------------------------------- |
| stamp            | time   | -                        | Message timestamp                              |
| executions       | uint32 | 100                      | Cumulative number of skill executions          |
| invoker          | string | voice_interaction.do_dog_behavior | Invoker, which may be part of a chain of invocations, with invokers separated by '.' |
| invoke_priority  | int32  | 15                       | Invocation execution priority                  |
| hold_time        | float32| 10.0                     | Invocation hold time                           |
| state            | int32  | 1                        | Skill execution status:<br>0: IDLE<br>1: EXECUTING<br>2: FINISH<br>3: HOLD_ON (invoker is holding this skill)<br>4: HOLD_OFF<br>5: DONE |
| start_stamp      | time   | -                        | Time when execution started                           |
| finish_stamp     | time   | -                        | Time when execution ended                          |


**3. Usage Example**

Reference: [agentos_examples](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agentos_examples)

## Holding and Releasing Skills

You can hold a skill without invoking the `execute` interface. During the time a skill is held, low-priority invocations will be rejected.

**1. Holding a Skill**

Implemented through a ROS service interface. The service name convention is: `/agent_skill/<skill name>/hold`, and the message type is [agent_msgs/Hold](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agent_msgs/srv/Hold.srv).

Message Definition:

| Field             | Type    | Example | Description                                                                                     |
| ----------------- | ------- | ------- | ----------------------------------------------------------------------------------------------- |
| invoker           | string  | test    | The invoker                                  |
| invoke_priority   | int32   | 15      | The priority of the invocation; the **smaller** the number, the **higher** the priority. 25 is high priority, 75 is low priority. Priority should not be lower than 1. |
| hold_time         | float32 | 60.0    | The hold time in seconds                                                                     |
| preempt           | uint32  | 0       | Whether to preempt ongoing skill invocations: 0: Do not preempt (default), 1: Preempt lower priority or same invoker and priority, 2: Preempt lower priority |

**2. Releasing a Skill**

To actively release a skill and stop holding it.

Implemented through a ROS service interface. The service name convention is: `/agent_skill/<skill name>/release_hold`, and the message type is `agent_msgs/ReleaseHold`.

Message Definition:

| Field    | Type   | Example | Description |
| -------- | ------ | ------- | ----------- |
| invoker  | string | test    | The invoker  |


**3. Usage Example**

Reference: [agentos_examples](https://github.com/AlphaDogDeveloper/agentos_sdk/tree/master/agentos_examples)

