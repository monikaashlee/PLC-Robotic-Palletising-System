# I/O and Tag Reference

## 1. Overview

The PLC program uses symbolic tags to represent operator commands, sensor signals, classification flags, system status and control outputs.

## 2. Operator and Safety Signals

| Tag | Description |
|---|---|
| `Start_PB` | Starts the system |
| `Stop_PB` | Stops the system |
| `Estop` | Emergency-stop status |
| `motor_overload` | Motor overload status |
| `Robot_Fault` | Robot fault status |

## 3. Detection and Classification Signals

| Tag | Description |
|---|---|
| `box_detected` | Indicates box detection |
| `small_box` | Small-box classification flag |
| `medium_box` | Medium-box classification flag |
| `large_box` | Large-box classification flag |

## 4. Gripper and Position Feedback

| Tag | Description |
|---|---|
| `gripper_ok` | Gripper feedback status |
| `At_Pick_Position` | Pick-position status tag |
| `At_Place_Position` | Place-position status tag |

## 5. Control and Status Tags

| Tag | Description |
|---|---|
| `system_running` | Indicates that the system is running |
| `Pick_Command` | Pick request |
| `Pick_Complete` | Pick completion status |
| `Place_Command` | Place request |
| `Place_Complete` | Place completion status |
| `Reject_Box` | Rejection decision output |
| `Reject_Conveyor` | Reject conveyor control tag |
| `conveyor_motor` | Conveyor motor control tag |
| `Infeed_Motor` | Infeed motor control tag |
| `robot_active` | Robot activity status |
| `pallet_full` | Pallet-full status |
| `Box_Count` | Box-count tag |
| `Layer_Count` | Layer-count tag |

## 6. Implementation Note

The tags listed above are declared in the project. The four-rung MainRoutine currently implements system-running control, rejection logic, pick-command generation and pick-completion confirmation. Other declared tags provide names for additional signals and functions but are not all used in the current ladder routine.
