# I/O and Tag Reference

This reference describes the user-defined tags in the revision 216 project export. It does not imply that physical I/O modules or field wiring are configured.

## Operator and safety-related signals

| Tag | Type | Use in routine |
|---|---|---|
| `Start_Button` | BOOL | Starts the sequence from idle. |
| `Stop_Button` | BOOL | Clears sequence-step bits. |
| `E_Stop` | BOOL | Software permissive used by start and movement rungs. |
| `Reset_Button` | BOOL | Resets the fault state when the other reset conditions are satisfied. |

## Sequence-state bits

| Tag | Type | Use |
|---|---|---|
| `Step_Idle` | BOOL | Idle sequence state. |
| `Step_ArmDown` | BOOL | Arm-down stage active. |
| `Step_Grip` | BOOL | Gripper stage active. |
| `Step_Extend` | BOOL | Arm-extension stage active. |
| `Step_ArmUp` | BOOL | Arm-up stage active. |

## Motion and feedback tags

| Tag | Type | Use |
|---|---|---|
| `Arm_Down` | BOOL | Arm-down command output. |
| `Gripper_Close` | BOOL | Gripper-close command output; unlatched during arm-up. |
| `Arm_Extend` | BOOL | Arm-extension command output. |
| `Arm_Up` | BOOL | Arm-up command output. |
| `Sensor_Position` | BOOL | Position feedback used in extension timeout and arm-up transition. |
| `Fault` | BOOL | Fault status set after the position timeout condition. |

## Timer tags

| Tag | Type | Preset | Use |
|---|---|---:|---|
| `T_ArmDown` | TIMER | 3,000 ms | Arm-down stage delay. |
| `T_Grip` | TIMER | 2,000 ms | Gripper stage delay. |
| `T_Fault` | TIMER | 5,000 ms | Timeout waiting for position feedback. |

## System tags

The export also includes engine-owned system tags such as `System_AlwaysOn`, `System_AlwaysOff`, `System_Clock_1s`, `System_Clock_5s`, `System_Scan_Count` and `System_Scan_First`. These are provided by the simulation environment and are not custom process I/O tags.
