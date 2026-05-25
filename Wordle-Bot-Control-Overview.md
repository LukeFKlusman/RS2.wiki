
```bash
ros2 topic pub /wordle_bot/start_mission std_msgs/msg/Bool "data: true" --once
```

This separation is intentional. It allows the system to queue and inspect the planned task sequence before physical robot movement begins.

---

## Key ROS 2 Interfaces Between Packages

| Direction | Topic | Message type | Purpose |
|---|---|---|---|
| Perception to high-level control | `/perception/gameboard_state` | `hl_control/msg/GameboardState` | Provides detected letter identities and poses. |
| Solver to high-level control | `/hl_control/word_request` | `std_msgs/msg/String` | Provides the target five-letter word. |
| High-level to low-level control | `/perception/letter_objects` | `wordlebot_control/msg/PickPlaceTask` | Sends ordered pick-and-place tasks. |
| High-level to MoveIt scene | `/wordle_bot/add_collision_object` | `moveit_msgs/msg/CollisionObject` | Adds detected letter blocks to the planning scene. |
| Operator or UI to low-level control | `/wordle_bot/start_mission` | `std_msgs/msg/Bool` | Starts execution of the queued task sequence. |
| Low-level control feedback | `/wordle_bot/robot_state` | `std_msgs/msg/String` | Reports whether the robot is `IDLE` or `RUNNING`. |
| Low-level control feedback | `/wordle_bot/mission_complete` | `std_msgs/msg/Bool` | Reports when all queued tasks are complete. |

---

## Package Responsibilities

### `hl_control`

`hl_control` is responsible for decision-making and task sequencing. It takes symbolic and spatial information from the perception and solver layers, converts the robot-space board state into the RL model's internal grid representation, runs the trained MaskablePPO policy, and converts the resulting action sequence back into robot-space pick-and-place tasks.

It does not perform robot trajectory planning, collision checking for arm motion, gripper control, or direct hardware control.

### `wordlebot_control`

`wordlebot_control` is responsible for physical execution. It receives `PickPlaceTask` messages, queues them, updates the MoveIt planning scene, builds pick-and-place plans, executes robot motion, controls the RG2 gripper, and publishes mission state feedback.

It does not decide the optimal order of letter movement or solve the Wordle task. It assumes that the incoming task sequence is already ordered by the high-level system.

---

## Quick Integration Test

To test the high-level and low-level interface without the full perception system, run the `hl_control` simulation publisher after the robot stack and both control nodes are running.

From the `hl_control` package directory:

```bash
python3 test/test_sim.py --ros-args \
  -p config_path:=$(pwd)/config/tc2_1_board.yaml \
  -p word:=CRANE
```

Then monitor the generated task messages:

```bash
ros2 topic echo /perception/letter_objects
```

Start execution once the tasks have been queued:

```bash
ros2 topic pub /wordle_bot/start_mission std_msgs/msg/Bool "data: true" --once
```

---

## Common Failure Points

| Symptom | Likely cause | Check |
|---|---|---|
| `hl_control` starts but does not solve | Missing word request or board state | Echo `/hl_control/word_request` and `/perception/gameboard_state`. |
| Task sequence publishes but robot does not move | Mission has not been started | Publish `/wordle_bot/start_mission`. |
| Robot fails to plan | Target pose unreachable or blocked by collision objects | Inspect RViz and MoveIt planning scene. |
| Collision objects do not appear | MoveIt or `wordlebot_control` not running | Confirm the planning scene is active before launching `hl_control`. |
| Build fails due to missing message type | `wordlebot_control` not built or sourced | Rebuild both packages and source `install/setup.bash`. |
| RL model fails to load | Missing MaskablePPO checkpoint or Python dependency | Check model path and install `stable-baselines3 sb3-contrib`. |

---

## Related Wiki Pages

Use this page as the integration overview. Refer to the detailed package documentation for implementation-level information:

- `hl_control` technical documentation
- `wordlebot_control` technical documentation



```bash
colcon build --packages-select wordlebot_control hl_control
source install/setup.bash
```

### Terminal 2: Start the UR + OnRobot Driver

Simulation / fake hardware:

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e \
  onrobot_type:=rg2 \
  use_fake_hardware:=true \
  launch_rviz:=false
```

Real robot:

```bash
ros2 launch ur_onrobot_control start_robot.launch.py \
  ur_type:=ur3e \
  onrobot_type:=rg2 \
  robot_ip:=192.168.0.191 \
  launch_rviz:=false
```

### Terminal 3: Start MoveIt

Simulation / fake hardware:

```bash
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e \
  onrobot_type:=rg2 \
  launch_rviz:=false
```

Real robot:

```bash
ros2 launch ur_onrobot_moveit_config ur_onrobot_moveit.launch.py \
  ur_type:=ur3e \
  onrobot_type:=rg2 \
  robot_ip:=192.168.0.191 \
  launch_rviz:=false
```

### Terminal 4: Start RViz

Recommended WordleBot RViz configuration:

```bash
ros2 launch wordlebot_control wordlebot_rviz.launch.py
```

Alternative UR OnRobot tutorial RViz:

```bash
ros2 launch ur_onrobot_hello_moveit tutorials_rviz.launch.py
```

### Terminal 5: Start the WordleBot Control Node

```bash
ros2 launch wordlebot_control wordle_bot_mtc.launch.py
```

**Terminal 6: Launch hl_control**

```bash
ros2 launch hl_control hl_control.launch.py
```

```bash
ros2 topic pub --once /perception/gameboard_state hl_control/msg/GameboardState \
  "{letters: [
    {letter: 'C', object_id: 'C_object_1',
     pose: {header: {frame_id: 'world'},
            pose: {position: {x: -0.30, y: 0.15, z: 0.040},
                   orientation: {x: 0.0, y: 0.0, z: 0.247, w: 0.969}}}},
    {letter: 'R', object_id: 'R_object_1',
     pose: {header: {frame_id: 'world'},
            pose: {position: {x: 0.30, y: 0.30, z: 0.040},
                   orientation: {x: 0.0, y: 0.0, z: 0.565, w: 0.825}}}},
    {letter: 'A', object_id: 'A_object_1',
     pose: {header: {frame_id: 'world'},
            pose: {position: {x: -0.075, y: 0.375, z: 0.040},
                   orientation: {x: 0.0, y: 0.0, z: -0.389, w: 0.921}}}},
    {letter: 'N', object_id: 'N_object_1',
     pose: {header: {frame_id: 'world'},
            pose: {position: {x: -0.30, y: 0.375, z: 0.040},
                   orientation: {x: 0.0, y: 0.0, z: 0.867, w: 0.498}}}},
    {letter: 'E', object_id: 'E_object_1',
     pose: {header: {frame_id: 'world'},
            pose: {position: {x: 0.30, y: 0.150, z: 0.040},
                   orientation: {x: 0.0, y: 0.0, z: -0.682, w: 0.732}}}}
  ]}"

ros2 topic pub --once /hl_control/word_request std_msgs/msg/String "{data: 'CRANE'}"
```

