<div align="center">

# Mulinex

**A configuration-driven `ros2_control` hardware interface for robots built on a Raspberry Pi 4, an mjbots Pi3Hat, and Moteus actuators.**

[![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros&logoColor=white)](https://docs.ros.org/en/humble/)
[![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04%20RT-E95420?logo=ubuntu&logoColor=white)](#requirements)
[![Raspberry Pi 4](https://img.shields.io/badge/Raspberry%20Pi-4-A22846?logo=raspberrypi&logoColor=white)](#requirements)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](#packages)
[![ros2_control](https://img.shields.io/badge/ros2__control-SystemInterface-4C9A2A)](#architecture)
<!-- TODO: add a license badge once the LICENSE file is in place, e.g.
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE) -->

[Highlights](#highlights) ·
[Robots](#robots) ·
[Architecture](#architecture) ·
[Getting started](#getting-started) ·
[Reproducing the results](#reproducing-the-results) ·
[Adding your robot](#adding-your-own-robot)

<img src="docs/images/architecture.jpg" alt="Mulinex architecture" width="100%">

</div>

Mulinex connects Moteus actuators to `ros2_control` over the Pi3Hat CAN-FD buses. Supporting a new robot takes a new **XACRO** and **YAML** file, not new code. The same workspace drives a wheeled base, a legged quadruped, a legged-tracked robot, and a legged-wheeled robot.

## Highlights

| | |
| --- | --- |
| 🔌 **Plug-in hardware interface** | `pi3hat_hw_interface/MoteusPi3Hat_Interface` implements `ros2_control`'s `SystemInterface`, with non-blocking asynchronous CAN-FD communication. |
| 🦿 **Any morphology** | Up to four actuator chains (one per limb), plus optional mjbots power-distribution boards. Wheels, legs, and tracks all use the same code. |
| 📝 **Configuration, not code** | Joints, CAN bus/ID, gains, limits, transmissions, and per-variable telemetry resolution (32/64 bit) are set in XACRO. Controllers, geometry, poses, and safety are set in YAML. |
| 🛞 **Unified controller** | `omni_controller` provides mecanum/differential wheel IK, leg references with rest/stand transitions, and runtime switching between IK and direct wheel control. |
| 🛡️ **Safety built in** | A state machine on temperature, battery voltage, and heartbeat, with damping, stop, or return-to-rest strategies. |
| 📊 **Live diagnostics** | `PacketPass` reports valid packets, cycle and write-to-read durations, and per-motor packet loss at runtime. |
| ⏱️ **Real-time ready** | Runs on a `PREEMPT_RT` kernel, with the communication thread pinned to a dedicated CPU core. |

## Robots

<p align="center">
  <img src="docs/images/robots.jpg" alt="Robots running Mulinex" width="80%">
  <br>
  <em>Top: wheeled (W) indoors and legged (L) on grass. Bottom: legged-tracked (LT) on a slope and legged-wheeled (LW) outdoors, lowering its body to pass under a bench.</em>
</p>

| Robot | Actuators | XACRO | YAML |
| --- | --- | --- | --- |
| Wheeled (W) | 4 mecanum wheels | `robot_w.xacro` | `robot_w.yaml` |
| Legged (L) | 8 leg joints (series-elastic) | `robot_l.xacro` | `robot_l.yaml` |
| Legged-tracked (LT) | 4 leg joints + 4 tracks | `robot_lt.xacro` | `robot_lt.yaml` |
| Legged-wheeled (LW) | 8 leg joints + 4 mecanum wheels | `robot_lw.xacro` | `robot_lw.yaml` |

XACRO files are in `src/pi3hat/pi3hat_hw_interface/urdf/` and YAML files in `src/pi3hat/pi3hat_hw_interface/config/`.

## Architecture

```mermaid
flowchart LR
    CMD["Commands<br/>(topics)"] --> CTRL["Controllers<br/>omni_controller"]
    CTRL --> HW["Hardware interface<br/>pi3hat_hw_interface"]
    HW <-->|CAN-FD| MOT["Moteus<br/>actuators"]
    HW --> BC["Broadcasters"]
    BC --> FB["Feedback &<br/>diagnostics (topics)"]
```

### Packages

```mermaid
flowchart BT
    MSGS["pi3hat_moteus_int_msgs<br/>message definitions"]
    LIB["moteus_pi3hat<br/>Pi3Hat CAN-FD + Moteus API"]
    HWI["pi3hat_hw_interface<br/>SystemInterface plugin"]
    OMNI["omni_controller<br/>wheel IK, legs, safety"]
    BASE["pi3hat_base_controller<br/>joint controller + broadcasters"]
    MSGS --> LIB --> HWI
    HWI --> OMNI
    HWI --> BASE
```

| Package | Role |
| --- | --- |
| `pi3hat_moteus_int_msgs` | `JointsCommand`, `JointsStates`, `DistributorsState`, `PacketPass` |
| `moteus_pi3hat` | Low-level C++ library for the Moteus API and the Pi3Hat CAN-FD transport |
| `pi3hat_hw_interface` | `SystemInterface` plugin, launch file, robot XACRO and YAML files |
| `omni_controller` | Wheel IK, leg/arm references, safety, odometry, diagnostics |
| `pi3hat_base_controller` | Standalone joint controller and `Pi3HatStateBroadcaster` |

## Getting started

### Requirements

- Raspberry Pi 4 with Ubuntu 22.04 and a `PREEMPT_RT` kernel ([tested image](https://github.com/ros-realtime/ros-realtime-rpi4-image/releases/tag/22.04.3_v5.15.98-rt62-raspi_ros2_humble))
- mjbots Pi3Hat r4.4 or newer and Moteus controllers (tested with Pi3Hat r4.5 and Moteus r4.11)
- `ros-humble-ros2-control`, `ros-humble-ros2-controllers`, `ros-humble-xacro`

<details>
<summary><b>Remaining system setup</b></summary>

- `bcm_host` library: `sudo ln /usr/lib/aarch64-linux-gnu/libbcm_host.so /usr/lib/libbcm_host.so.0`
- Python moteus library: `pip3 install moteus==0.3.67 moteus_pi3hat`
- Detailed Raspberry Pi setup: [src/pi3hat/README.md](src/pi3hat/README.md)

</details>

<details>
<summary><b>No Raspberry Pi at hand? Build in Docker (ARM64 on x86)</b></summary>

```bash
make build    # build the image
make start    # start the container
make attach   # open a shell in the container (workspace mounted at /ws/)
make stop     # stop the container
```

</details>

### Build and launch

```bash
colcon build --symlink-install
source install/local_setup.bash

ros2 launch pi3hat_hw_interface moteus_pi3hat_interface.launch.py \
  urdf_file:=robot_w.xacro conf_file:=robot_w.yaml
```

> [!TIP]
> Add `record_bag:=true` to record all topics (except camera and lidar) to a rosbag.

### Drive

The controller starts **inactive**. Activate it, then publish a twist at least at the `input_frequency` set in the YAML file:

```bash
ros2 service call /omni_controller/activate_srv std_srvs/srv/SetBool "{data: true}"
ros2 topic pub --rate 100 /omni_controller/twist_cmd geometry_msgs/msg/Twist \
  "{linear: {x: 0.2, y: 0.0}, angular: {z: 0.0}}"
```

Robots with legs move between poses with `~/stand_srv` and `~/rest_srv`, and leg joints are commanded with `JointsCommand` messages on `~/joints_reference`.

> [!IMPORTANT]
> If the safety heartbeat is enabled, an external computer must publish `std_msgs/msg/Empty` on `/nuc_heartbeat`. Otherwise the safety state machine goes to its critical state.

> [!WARNING]
> Emergency stop: `ros2 service call /omni_controller/emergency_srv std_srvs/srv/SetBool "{data: true}"`

<details>
<summary><b>Main topics</b></summary>

| Topic | Type | Description |
| --- | --- | --- |
| `/omni_controller/twist_cmd` | `geometry_msgs/msg/Twist` | Base velocity command |
| `/omni_controller/joints_reference` | `pi3hat_moteus_int_msgs/msg/JointsCommand` | Setpoints for leg/arm joints |
| `/omni_controller/joints_state` | `pi3hat_moteus_int_msgs/msg/JointsStates` | Full joint telemetry |
| `/omni_controller/performance` | `pi3hat_moteus_int_msgs/msg/PacketPass` | Communication diagnostics (`pub_performance: true`) |
| `/omni_controller/safety_state` | `std_msgs/msg/UInt8` | 0 NORMAL · 1 WARNING · 2 CRITICAL · 3 DAMPING · 4 STOPPED |

Every parameter, topic, and service is documented in the [Usage Guide](docs/usage_guide.md).

</details>

## Reproducing the results

All measurements rely on the communication diagnostics published when `pub_performance: true`:

```bash
ros2 topic echo /omni_controller/performance   # PacketPass
# valid [%], cycle_dur [s], write2read_dur [s], name[], pack_loss[] [%]
```

### Communication benchmark

A host PC is connected by Ethernet, isolating CAN-FD performance from the high-level link. Four CAN-FD buses carry one, two, or three actuators each (4, 8, or 12 in total):

| Bus | 1 actuator/chain | 2 actuators/chain | 3 actuators/chain |
| :-: | :-: | :-: | :-: |
| 1 | M1 | M1, M2 | M1, M2, M9 |
| 2 | M3 | M3, M4 | M3, M4, M10 |
| 3 | M5 | M5, M6 | M5, M6, M11 |
| 4 | M7 | M7, M8 | M7, M8, M12 |

Every configuration is obtained by editing only the XACRO file:

- **Timeouts** (in nanoseconds, `<hardware>` block): `timeout_ns` swept from 0.75 to 1.75 ms, and `min_tx_wait_ns` = `rx_extra_wait_ns` swept from 0.05 to 0.1 ms. The controller manager ran at 500 Hz, for 300 s per configuration.
- **Payload width:** per-joint telemetry resolution (`position_res`, `velocity_res`, `torque_res`, …) set to **32** or **64**.
- **IMU:** `request_attitude` set to **0** or **1**.

<details>
<summary><b>What each timing parameter does</b></summary>

| Parameter | Effect on each communication cycle |
| --- | --- |
| `min_tx_wait_ns` | Minimum wait after the last transmission |
| `rx_extra_wait_ns` | Extra wait after each received frame |
| `timeout_ns` | Upper bound on the wait; only acts when a reply is missing |
| `rx_baseline_wait_ns` | Fixed part of the library's estimate of the worst-case reply latency of one device; adds a further lower bound on the wait |

The benchmark was run with an earlier release of the Pi3Hat library that did not have `rx_baseline_wait_ns`; the other three parameters have the same meaning in the current release. To get comparable timing, keep `rx_baseline_wait_ns` at its minimum (about 200 µs on an isolated CPU core).

</details>

<!-- TODO: add the analysis script and recorded logs, e.g. benchmark/analyze.py and
     benchmark/data/, and the command that regenerates the results below. -->

**Reference results.** The best trade-off between delay, jitter (standard deviation of the cycle period), valid cycles, and packet loss for every load is reached with **`timeout_ns` = 1.5 ms** and **`min_tx_wait_ns` = `rx_extra_wait_ns` = 0.05 ms**. Because `timeout_ns` only acts when a reply is missing, the results change little with it. At that setting:

| Actuators per chain | Mean delay | Jitter | Valid cycles | Packet loss |
| :-: | :-: | :-: | :-: | :-: |
| 1 | 0.81–1.08 ms | 32–54 µs | ≥ 99.99 % | 0 % |
| 2 | 1.08–1.10 ms | 76–80 µs | 100 % | 0 % |
| 3 | 1.31–1.32 ms | 78–81 µs | ≥ 99.66 % | ≤ 0.028 % (64-bit only) |

> [!NOTE]
> Chain length dominates timing; payload width and IMU traffic matter much less. Spreading actuators over the available buses is the cheapest way to improve it.

### Robot experiments

Each experiment uses the robot's XACRO/YAML pair, the timeouts selected above, `record_bag:=true`, and `pub_performance: true`.

<!-- TODO: describe how the leg IK / gait references are generated and launched
     (node, package, on the Pi or on an external computer), and add the logs and
     plotting scripts, e.g. experiments/. -->

**Reference communication performance** (from `/omni_controller/performance`):

| Robot | Actuators | Mean cycle duration | Packet-loss events |
| :-: | :-: | :-: | --- |
| W | 4 | 0.789 ms | 0 |
| L | 8 | 0.939 ms | 0 |
| LT | 8 | 0.988 ms | 0 on flat ground; hip 2, track 7 on the slope |
| LW | 12 | 2.876 ms | wheels 4 indoors; 0 outdoors |

## Adding your own robot

1. **XACRO:** create `<robot>.xacro` in `pi3hat_hw_interface/urdf/`. Declare each joint (CAN bus and ID, Moteus gains, limits, transmission, telemetry resolution) and the `<hardware>` block (timeouts, CPU affinity, IMU).
2. **YAML:** create `<robot>.yaml` in `pi3hat_hw_interface/config/` with the controller-manager rate, controllers, wheel geometry, rest/stand poses, and safety thresholds.
3. **Launch** with `urdf_file:=<robot>.xacro conf_file:=<robot>.yaml`.
4. **Check** `/omni_controller/performance`. If you change how many actuators share a bus, re-run the [benchmark](#communication-benchmark) to re-tune the timeouts.

See the [Usage Guide](docs/usage_guide.md) for every parameter.

<details>
<summary><b>Common pitfalls</b></summary>

- **Wrong IDs or buses.** Each joint's `id` must match the CAN ID stored on its Moteus controller (check with `moteus_tool --info`), and `bus` must match the Pi3Hat connector it is wired to.
- **Base does not move.** Twist commands published slower than `input_frequency` trigger a deadline timeout. Leg joints hold their last position when no reference arrives within `joints_reference_timeout`.
- **Unexpected stop.** Over-temperature, low battery voltage, or a missing heartbeat drive the safety state machine to its critical strategy. Fix the cause, then re-enable the controller with `activate_srv`.
- **Motor fault on start.** Unused `effort` entries in `JointsCommand` must be NaN; an unintended zero can fault the motor.

</details>

## Development

```bash
sudo apt install npm
pip install pre-commit
pre-commit install          # hooks then run on every commit
pre-commit run --all-files  # run them manually
```

<!-- TODO: add a LICENSE file to the repository and a "License" section here. -->
