
# Humanoid Robot + Home Edge GenAI System Design

This document summarizes the full design we discussed:

- A **home edge GenAI box** placed near a TV / smart-home monitor.
- A **battery-powered humanoid robot** that walks, talks, and docks to a **charging station**.
- The **architecture, sensors, information flow, and ROS 2 graph** that ties everything together.

---

## 1. Home Edge GenAI Box (Near TV / Smart-Home Monitor)

### 1.1 Goals

- Behave like a **local Alexa / Fire TV–style assistant**:
  - Always-on voice commands.
  - Smart-home control (lights, AC, TV, etc.).
  - Media and app control on the TV.
- Provide **GenAI inference** for:
  - Robot conversations.
  - General question answering.
  - Simple planning and summarisation.

This is a **fixed, mains-powered** brain with more compute than the robot.

### 1.2 Hardware Options

#### Option A – Best Value: Intel N100 Mini PC

- CPU: Intel N100 (or similar low-power x86)
- RAM: **16 GB** (sweet spot)  
- Storage: **256–512 GB SSD**
- Form factor: small, VESA-mountable mini PC
- Power: ~10–20 W typical

Good for:

- One or two **small/medium LLMs** (3–7B, quantized).
- Voice stack (STT/TTS), Home Assistant, and some camera streams.
- API endpoint for robots and smart-home devices.

#### Option B – Budget: Raspberry Pi 5 (8 GB)

- CPU: Broadcom SoC, quad-core
- RAM: 8 GB
- Storage: microSD or USB SSD
- Needs **active cooling** (case + fan)

Good for:

- Home Assistant + automation.
- Wake word + STT/TTS + basic LLM (small, quantized).
- Light local AI; heavier LLMs may need cloud/offload.

#### Option C – DIY Small Desktop (More Powerful, Still Reasonable)

- Example:
  - CPU: **AMD Ryzen 5 5600G** (6c/12t with integrated GPU)
  - Motherboard: B550 micro-ATX
  - RAM: 16–32 GB DDR4
  - Storage: 500 GB–1 TB NVMe SSD
  - PSU: 450–550 W 80+ Bronze
  - Case: Small HTPC / small tower

Good for:

- Running multiple models or bigger LLMs.
- Acting as both **home server + dev machine**.

### 1.3 Software Stack on the Edge Box

- OS: Linux (e.g., Ubuntu Server/Desktop)
- Container runtime: Docker or Podman

**Core services:**

1. **LLM Server**
   - Tools: Ollama, LM Studio, or custom backend.
   - Models: 3–7B quantized (Llama 3, Mistral, etc.).

2. **Home Assistant**
   - Smart-home integration:
     - Lights, switches, AC, TV/Fire TV/Android TV, sensors.

3. **Voice Backend (Optional)**
   - If some speech processing is done on the edge:
     - Whisper (STT)
     - Piper (TTS)
   - Or just LLM + intent handling, with the robot doing STT/TTS onsite.

4. **Robot API / ROS Bridge**
   - HTTP, WebSocket, or ROS 2 bridge for:
     - LLM requests from robot.
     - Smart-home control commands.
     - High-level tasks and logging.

---

## 2. From Edge Box to Robots

### 2.1 Companion Computer Pattern

For any mobile robot (including humanoids):

- **Microcontrollers**:
  - Low-level motor control, safety, sensor reading.
- **Companion computer**:
  - Higher-level control, AI inference, ROS 2, mapping, planning.

For the humanoid:

- Companion computer is **Jetson Orin Nano** (or similar).
- Microcontrollers manage joints, sensors, and safety.
- Home edge box provides extra GenAI and smart-home intelligence.

---

## 3. High-Level System Architecture (Humanoid + Edge + Dock)

```text
+---------------------------+           Wi-Fi / LAN         +-----------------------------+
|         User              |  <------------------------->  |       Home Edge Box         |
| - Voice / TV remote       |                               |  (LLM + Smart Home Brain)   |
+---------------------------+                               |                             |
                                                           |  - LLM (Ollama etc.)        |
                                                           |  - Home Assistant           |
                                                           |  - Robot API / ROS bridge   |
                                                           +--------------+--------------+
                                                                          ^
                                                                          |
                                                                          | Wi-Fi
                                                                          v
                                                           +-----------------------------+
                                                           |        Humanoid Robot       |
                                                           |   (Onboard AI + Control)    |
                                                           |                             |
                                                           |  Jetson Orin Nano (ROS 2)   |
                                                           |    + Voice, Vision, Motion  |
                                                           +--------------+--------------+
                                                                          ^
                                                                          |
                                                                          v
                                                           +-----------------------------+
                                                           |     Charging Dock / Base    |
                                                           |  - Power supply / charger   |
                                                           |  - Contact pads + funnel    |
                                                           |  - Fiducial marker (tag)    |
                                                           +-----------------------------+


---

4. Humanoid On-Board Electronics & Sensors

4.1 Brain & Nerves Diagram

+----------------------+
                                    |   Wi-Fi Module       |
                                    | (on Jetson or USB)   |
                                    +----------+-----------+
                                               |
                      +------------------------+------------------------+
                      |                                                 |
                +-----v------------------+                       (To Home Edge Box)
                |   Jetson Orin Nano     |<------------------------ Wi-Fi TCP/WS/ROS
                |  (Main Compute, ROS 2) |
                +-----+---------+--------+
                      |         |
         High-level   |         |   High-bandwidth
         control      |         |   sensors
                      |         |
        +-------------v-+   +---v-------------------------+
        |  Motor/IO MCU |   |   Vision & Audio Sensors   |
        | (Teensy/STM32)|   |                             |
        +------+--------+   |  - RGB-D / Depth Camera    |
               |            |  - Head IMU (optional)     |
               |            |  - Mic / Mic array         |
               |            |  - Speaker (via amp)       |
               |            +----------------------------+
      Low-level|
      control  |
               v
    +----------+----------+       +------------------+
    | Servo / Actuator    |  ...  | Servo / Actuator |  (Arms, legs,
    | Bus (RS-485 / TTL)  +-------+ Bus              |   head, torso)
    +----------+----------+       +------------------+
               |
               v
     +---------+---------+
     |   Smart Servos    |
     | (joints) + encod. |
     +---------+---------+

+---------------------------+      +-------------------------+
|    Body Sensors           |      |      Power System       |
| - Torso IMU               |      | - Battery pack (24 V)  |
| - Foot FSR/pressure       |      | - BMS                  |
| - Bumper switches (legs)  |      | - DC-DC 24->19/12/5 V  |
| - Touch sensors (hands)   |      | - Power rails to MCU,  |
+-------------+-------------+      |   Jetson, servos       |
              |                    +------------------------+
              +------> MCU / Jetson via analog/I2C/SPI

4.2 Sensors (What & Where)

Vision & audio (head):

RGB-D / depth camera → USB or MIPI → Jetson

Microphone / mic array → USB → Jetson

Speaker + amplifier → Audio out / I2S / USB audio from Jetson


Inertial & state:

Torso IMU (9-DOF) → I2C/SPI → MCU or Jetson

Optional head IMU → I2C/SPI → MCU/Jetson


Joint feedback:

Smart servos (Dynamixel or similar) on RS-485/TTL bus:

Provide joint angle, speed, temperature, bus voltage.

Read by MCU, forwarded to Jetson via a ROS bridge.



Contact & tactile:

Foot pressure sensors / FSRs → analog on MCU

Bumper switches (shins/torso) → digital inputs on MCU

Touch sensors on hands/chest → digital/analog on MCU


Power & health:

Battery voltage/current (from BMS or shunt) → MCU ADC / BMS comms → Jetson (via ROS)

Temperature sensors near power electronics → MCU → Jetson


Docking-related:

Contact detection for charging pads → digital/analog to MCU

AprilTag / fiducial marker at dock (static object) → detected via camera → Jetson



---

5. Shopping Lists

5.1 Home Edge Box (Fixed, Near TV)

Must-have:

Mini PC or DIY PC:

Intel N100 / similar CPU

16–32 GB RAM

256–512+ GB SSD


Runs:

LLM server (Ollama, etc.)

Home Assistant

Robot API / ROS bridge



5.2 On-Robot Main Compute

Must-have:

Jetson Orin Nano Developer Kit (8 GB)

128–256 GB microSD and/or NVMe SSD

Wi-Fi (built-in or via USB module)


5.3 Humanoid Body (Actuators & Frame)

Quick-start (cheaper):

1× 17-DOF humanoid frame kit (metal frame + hobby servos)


More “company-like”:

20–24× smart servos (Dynamixel-class, RS-485/TTL)

Matching humanoid frame & brackets:

Aluminum + 3D-printed custom parts



5.4 Low-Level Control Electronics

1–3× microcontroller boards:

Teensy 4.1 / STM32 Nucleo / ESP32


RS-485/TTL interface hardware (if using smart servos)

Power distribution board / fuse block


5.5 Sensors

1× RGB-D camera (head)

1× Torso IMU (9-DOF)

1× USB mic / mic array

1× Small speaker + amplifier module

Foot FSRs or pressure sensors

Bumper switches (legs/shins/torso)

Touch sensors (hands/chest) – optional


5.6 Power System

1× Pre-built battery pack with BMS:

~24 V nominal, 10–20 Ah (Li-ion or LiFePO₄)


2–3× DC-DC converters:

24 → 19 V (Jetson)

24 → 12 V (servos/aux)

24 → 5 V (MCUs, sensors, USB)


Fuses / resettable breakers per rail

Proper connectors (e.g., XT60) and wiring


5.7 Docking & Charging Station

Dock side:

Charger / DC power supply matched to battery pack

Spring-loaded contacts or contact pads (charging terminals)

3D-printed or metal funnel/guide so robot feet slide into place

Printed fiducial marker (AprilTag / ArUco) above dock


Robot side:

Matching contact pads on shins or feet

A sense line for contact detection to MCU

Software logic to enable/disable charging via relay or control line


5.8 Tools & Misc

Soldering iron + solder

Crimping tool + assorted connectors (JST, Dupont, Molex)

Assorted screws, standoffs, thread-locker

Access to a 3D printer (for brackets and dock structure)



---

6. Information Flow Examples

6.1 Voice Interaction Flow

[User] 
  |
  | 1. Speaks ("What's the weather? Turn on the lights.")
  v
[Mic / Mic Array]
  |
  | 2. Audio stream
  v
[Jetson - Voice Node]
  |
  | 3. Wake-word detection: Is this for the robot?
  |    If yes -> record audio clip.
  v
[Jetson - STT (Whisper)]
  |
  | 4. Convert audio -> text
  v
[Jetson - Dialog Router Node]
  | 5. Classify intent:
  |    - Robot action (gesture, move, look)
  |    - Smart home / chat query
  |
  +-----------------------+---------------------------+
  |                       |
  | (Robot action)        | (Smart-home / Q&A)
  v                       v
[ROS 2 Action Goals]      [Send text query to Home Edge Box over Wi-Fi]
(“raise right arm”,       |
 “turn 15° left”, etc.)   |
                          v
                    [Home Edge Box - LLM / HA]
                          |
                          | 6. LLM generates answer and/or HA command
                          v
                    [Home Edge Box - Robot API]
                          |
                          | 7. Reply text + optional command back to robot
                          v
                    [Jetson - Dialog Node]
                          |
                          | 8. Send TTS text, plus any motion commands
                          v
                    [Jetson - TTS (Piper) + Speaker]
                          |
                          | 9. Synthesized voice out of speaker
                          v
                        [User hears reply]


---

6.2 Walking / Balancing Control Loop

[Body sensors]                     [Joint servos]
- IMU (torso)                      - Joint angle, torque, temp
- Foot FSR                         - Bus voltage
- Bumpers
      |                                   |
      | 1. Sensor readings                | 1b. Servo feedback
      v                                   v
[Motor/IO MCU]  -------------------->  (same MCU or servo bus)
      |
      | 2. Package data + stream via UART/USB/CAN
      v
[Jetson - State Estimator Node]
      |
      | 3. Fuse IMU + joints + contacts -> robot pose & balance state
      v
[Jetson - Gait / Motion Planner]
      |
      | 4. Plan next step / joint targets
      v
[Jetson - Trajectory Generator Node]
      |
      | 5. Send joint position/velocity targets
      v
[Motor/IO MCU]
      |
      | 6. Low-level PWM/servo commands, enforce limits
      v
[Smart Servos] ----> execute motion
      |
      | 7. New feedback
      v
(loop back to step 1)

This loop is fully local to the robot (no Wi-Fi needed) for safety and responsiveness.


---

6.3 Docking & Charging Flow

[Home Edge Box / Schedule]
  |
  | 1. "Battery low" event from robot, or scheduled bedtime
  v
[Robot (Jetson) - Docking Manager]
  |
  | 2. Check battery state + map; decide to dock
  | 3. Plan path near the dock pose
  v
[Navigation Stack (ROS 2)]
  |
  | 4. Uses depth camera / map to walk near dock
  v
[Depth Camera + Tag Detection Node]
  |
  | 5. Detects AprilTag / docking marker, computes precise pose
  v
[Docking Controller Node]
  |
  | 6. Generates fine-alignment motions
  v
[Motor/IO MCU + Servos]
  |
  | 7. Step forward / lean until contact pads engage
  v
[Charging Contacts + MCU sense]
  |
  | 8. Detect contact (voltage sense / digital line)
  v
[Power / Charge Control]
  |
  | 9. Close relay / enable charger input from dock
  v
[Battery & BMS]
  |
  | 10. Charging current flows
  v
[Jetson - System Status Node]
  |
  | 11. Updates battery & dock status to Home Edge Box


---

7. ROS 2 Architecture & Topics

7.1 Node Groups

Core / state / navigation

Motor control (Jetson ↔ MCU ↔ servos)

Perception (camera, IMU, body sensors)

Voice / dialog / LLM

Docking

Power & health

Edge-box communication



---

7.2 Core & Navigation Nodes

robot_state_publisher

Subscribes:

/joint_states (sensor_msgs/JointState)


Publishes:

/tf, /tf_static



state_estimator_node

Subscribes:

/imu/data (sensor_msgs/Imu)

/joint_states (sensor_msgs/JointState)

/foot_contacts (humanoid_msgs/FootContact)


Publishes:

/humanoid/state (humanoid_msgs/RobotState)

/odom (nav_msgs/Odometry)



Navigation (Nav2 stack)

Subscribes:

/map (nav_msgs/OccupancyGrid)

/odom (nav_msgs/Odometry)

/goal_pose (geometry_msgs/PoseStamped)


Actions:

/navigate_to_pose (nav2_msgs/action/NavigateToPose)


Publishes:

/cmd_vel (geometry_msgs/Twist)

/path (nav_msgs/Path)




---

7.3 Motor Control Nodes

joint_controller_node (Jetson)

Subscribes:

/joint_trajectory (trajectory_msgs/JointTrajectory)


Publishes:

/mcu/joint_command (humanoid_msgs/JointCommand)


Subscribes:

/mcu/joint_feedback (humanoid_msgs/JointFeedback)


Publishes:

/joint_states (sensor_msgs/JointState)



mcu_bridge_node

Subscribes:

/mcu/joint_command (humanoid_msgs/JointCommand)


Publishes:

/mcu/joint_feedback (humanoid_msgs/JointFeedback)

/foot_contacts (humanoid_msgs/FootContact)

/bumper_states (humanoid_msgs/BumperState)

/battery/raw (humanoid_msgs/BatteryRaw)




---

7.4 Perception Nodes

camera_driver

Publishes:

/camera/color/image_raw (sensor_msgs/Image)

/camera/depth/image_raw (sensor_msgs/Image)

/camera/color/camera_info (sensor_msgs/CameraInfo)

/camera/depth/camera_info (sensor_msgs/CameraInfo)



imu_driver

Publishes:

/imu/data (sensor_msgs/Imu)



body_sensors_node

Publishes:

/foot_contacts (humanoid_msgs/FootContact)

/bumper_states (humanoid_msgs/BumperState)

/touch_sensors (humanoid_msgs/TouchState)



tag_detector_node

Subscribes:

/camera/color/image_raw

/camera/color/camera_info


Publishes:

/dock_tag_detections (humanoid_msgs/DockTagArray)

/dock_pose (geometry_msgs/PoseStamped)




---

7.5 Voice / Dialog / LLM Nodes

audio_capture_node

Publishes:

/audio/in (audio_common_msgs/AudioData)



wake_word_node

Subscribes:

/audio/in


Publishes:

/wake_word_detected (std_msgs/Bool or std_msgs/String)

/audio/segment (audio_common_msgs/AudioData)



stt_node (Whisper)

Subscribes:

/audio/segment


Publishes:

/stt/text (std_msgs/String)



dialog_router_node

Subscribes:

/wake_word_detected

/stt/text


Publishes:

/dialog/intent (humanoid_msgs/Intent)

/dialog/robot_action (humanoid_msgs/RobotAction)

/dialog/llm_request (humanoid_msgs/LLMRequest)

/dialog/tts_text (std_msgs/String)



llm_client_node

Subscribes:

/dialog/llm_request


Publishes:

/dialog/llm_response (humanoid_msgs/LLMResponse)


Talks to edge box LLM API over HTTP/WebSocket.


dialog_fuser_node (optional)

Subscribes:

/dialog/llm_response

/dialog/intent


Publishes:

/dialog/robot_action

/dialog/tts_text



tts_node (Piper)

Subscribes:

/dialog/tts_text


Publishes:

/audio/out (audio_common_msgs/AudioData)



speaker_node

Subscribes:

/audio/out


Sends audio to speaker hardware.



---

7.6 Docking & Charging Nodes

dock_manager_node

Subscribes:

/humanoid/state (humanoid_msgs/RobotState)

/dock_pose (geometry_msgs/PoseStamped)

/battery/state (sensor_msgs/BatteryState)


Publishes / uses:

Navigation goals to /navigate_to_pose (action)

Fine motion via /dock/cmd_vel (geometry_msgs/Twist)

/dock/state (humanoid_msgs/DockState)



dock_alignment_controller_node

Subscribes:

/dock_pose


Publishes:

/dock/cmd_vel (geometry_msgs/Twist)


Also considers /cmd_vel from nav2 for blending.


charging_control_node

Subscribes:

/dock/state

/mcu/charge_contact (std_msgs/Bool)


Publishes:

/charge/enable (std_msgs/Bool)

/battery/state (sensor_msgs/BatteryState)




---

7.7 Power & Health Nodes

battery_monitor_node

Subscribes:

/battery/raw (humanoid_msgs/BatteryRaw)


Publishes:

/battery/state (sensor_msgs/BatteryState)



system_health_node

Subscribes:

/battery/state

/mcu/temperature (humanoid_msgs/TemperatureArray)

/joint_states


Publishes:

/system/health (humanoid_msgs/SystemHealth)




---

7.8 Edge Box Communication

On the robot:

llm_client_node and optional edge_bridge_node.


On the edge box:

edge_llm_server_node – wraps LLM backend.

home_assistant_bridge_node – maps intents to Home Assistant and returns messages for robot to speak or act on.


Communication can be via:

rosbridge_websocket, or

Custom HTTP/WebSocket calls, with robot nodes publishing/consuming local topics.



---

8. Topic Cheat Sheet

Sensors:

/camera/color/image_raw – sensor_msgs/Image

/camera/depth/image_raw – sensor_msgs/Image

/camera/*/camera_info – sensor_msgs/CameraInfo

/imu/data – sensor_msgs/Imu

/foot_contacts – humanoid_msgs/FootContact

/bumper_states – humanoid_msgs/BumperState

/touch_sensors – humanoid_msgs/TouchState


State & motion:

/joint_states – sensor_msgs/JointState

/humanoid/state – humanoid_msgs/RobotState

/joint_trajectory – trajectory_msgs/JointTrajectory

/cmd_vel – geometry_msgs/Twist

/odom – nav_msgs/Odometry

/map – nav_msgs/OccupancyGrid


Voice:

/audio/in – audio_common_msgs/AudioData

/audio/out – audio_common_msgs/AudioData

/stt/text – std_msgs/String

/dialog/tts_text – std_msgs/String

/dialog/intent – humanoid_msgs/Intent


Docking:

/dock_pose – geometry_msgs/PoseStamped

/dock/cmd_vel – geometry_msgs/Twist

/dock/state – humanoid_msgs/DockState


Power & health:

/battery/state – sensor_msgs/BatteryState

/battery/raw – humanoid_msgs/BatteryRaw

/charge/enable – std_msgs/Bool

/system/health – humanoid_msgs/SystemHealth



---

9. Next Steps

With this document, you can:

Start from a minimal version:

One humanoid frame,

Jetson Orin Nano,

A single MCU,

A basic dock,

A subset of ROS 2 nodes (camera, IMU, joint control, simple voice).


Gradually add:

Docking behaviors,

Better balancing and gait,

Full voice + LLM integration with the home edge box.



This file is meant as a living design doc you can refine while you build and test the system.

