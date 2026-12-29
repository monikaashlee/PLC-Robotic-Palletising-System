# PLC Robotic Palletising Sequence

A ladder-logic PLC simulation implementing a step-based robotic arm and gripper sequence, with timed transitions, position monitoring, fault detection, reset handling and stop logic.

> **Project evidence:** This repository includes the revision 216 Scan Cycle Labs project export and screenshots captured directly from the original screen recordings. The demo video link can be added below after uploading the recording to an accessible video host.

## Project at a glance

| Item | Details |
|---|---|
| Environment | Scan Cycle Labs |
| Program | `MainProgram` |
| Routine | `MainRoutine` |
| Language | Ladder Logic (LD) |
| Enabled rungs | 18 |
| Instructions | 61 (as displayed in the recorded editor) |
| Scan mode | Classic |
| Configured scan time | 20 ms |
| Project export | Revision 216 |

## Demonstration

**Video demo:** [Watch the PLC project demonstration](project-demo.mp4)

The original screen recording shows the ladder routine, tag table and runtime behaviour. Replace the placeholder above with the unlisted YouTube or other shareable video URL.

## Screenshots from the original recording

### Main ladder routine – fault monitoring and reset

![Ladder rungs 8 to 11](docs/images/ladder-rungs-08-to-11.jpg)

### Fault timer and reset logic

![Fault detection and reset logic](docs/images/fault-detection-and-reset.jpg)

### Global tags and timer structures

![Global tags and timers](docs/images/global-tags-and-timers.jpg)

### Project runtime view

![Project runtime overview](docs/images/project-runtime-overview.jpg)

## Functional sequence

1. **Start and initialise:** `Start_Button`, `E_Stop` and `Step_Idle` conditions latch the `Step_ArmDown` state.
2. **Arm-down stage:** `Arm_Down` is energised while the arm-down step is active and the emergency-stop condition is clear. `T_ArmDown` supervises the stage.
3. **Grip stage:** When `T_ArmDown.DN` is true, the logic latches `Step_Grip` and clears `Step_ArmDown`. `Gripper_Close` is commanded and `T_Grip` supervises the grip interval.
4. **Arm extension:** When `T_Grip.DN` is true, the sequence advances to `Step_Extend`. `Arm_Extend` is enabled only when E-stop and fault conditions are clear.
5. **Position supervision:** While extending and while `Sensor_Position` is not active, `T_Fault` runs. If the timer completes while the sensor is still inactive, `Fault` is set.
6. **Arm-up stage:** When `Step_Extend` and `Sensor_Position` are both true, `Step_ArmUp` is latched and the extend step is cleared. The arm-up output is then controlled with an E-stop permissive.
7. **Release and return to idle:** During the arm-up step, the gripper-close command is unlatched. The sequence then returns to `Step_Idle`.
8. **Reset and stop:** Fault reset requires `Fault`, `Reset_Button` and a clear E-stop. `Stop_Button` clears the active sequence-step bits.

## Ladder routine – rung-by-rung reference

| Rung | Logic / purpose |
|---:|---|
| 0 | Start condition: `Start_Button` AND NOT `E_Stop` AND `Step_Idle` → latch `Step_ArmDown`. |
| 1 | When `Step_ArmDown` is active, unlatch `Step_Idle`. |
| 2 | `Step_ArmDown` AND NOT `E_Stop` → `Arm_Down` output. |
| 3 | `Step_ArmDown` enables the `T_ArmDown` on-delay timer (3,000 ms preset). |
| 4 | `T_ArmDown.DN` latches `Step_Grip` and unlatches `Step_ArmDown`. |
| 5 | `Step_Grip` AND NOT `E_Stop` → `Gripper_Close` output. |
| 6 | `Step_Grip` enables the `T_Grip` on-delay timer (2,000 ms preset). |
| 7 | `T_Grip.DN` latches `Step_Extend` and unlatches `Step_Grip` (parallel branch). |
| 8 | `Step_Extend` AND NOT `E_Stop` AND NOT `Fault` → `Arm_Extend` output. |
| 9 | `Step_Extend` AND NOT `Sensor_Position` enables `T_Fault` (5,000 ms preset). |
| 10 | `T_Fault.DN` AND NOT `Sensor_Position` → `Fault` output. |
| 11 | With `Fault`, `Reset_Button` and NOT `E_Stop`, clear the step bits and fault, and latch `Step_Idle`. |
| 12 | `Step_Extend` AND `Sensor_Position` latches `Step_ArmUp`. |
| 13 | When `Step_ArmUp` is active, unlatch `Step_Extend`. |
| 14 | `Step_ArmUp` AND NOT `E_Stop` → `Arm_Up` output. |
| 15 | `Step_ArmUp` AND NOT `E_Stop` → unlatch `Gripper_Close` (release command). |
| 16 | `Step_ArmUp` returns the sequence to `Step_Idle` and unlatches `Step_ArmUp` (parallel branch). |
| 17 | `Stop_Button` clears the sequence-step bits, including `Step_Idle`. |

## Key tags

| Tag | Role |
|---|---|
| `Start_Button` | Starts the sequence when the idle and E-stop permissives are satisfied. |
| `Stop_Button` | Clears sequence-step states. |
| `E_Stop` | Emergency-stop status used as a permissive in motion and start logic. |
| `Reset_Button` | Resets a latched fault and returns the sequence to idle when reset permissives are met. |
| `Step_Idle` | Idle state of the sequence. |
| `Step_ArmDown` | Arm-down sequence state. |
| `Step_Grip` | Gripper-close sequence state. |
| `Step_Extend` | Arm-extension sequence state. |
| `Step_ArmUp` | Arm-up / return sequence state. |
| `Arm_Down` | Arm-down command output. |
| `Gripper_Close` | Gripper-close command output. |
| `Arm_Extend` | Arm-extension command output. |
| `Arm_Up` | Arm-up command output. |
| `Sensor_Position` | Position feedback used to advance the sequence and supervise extension. |
| `Fault` | Fault status set when the position sensor remains inactive until the fault timer completes. |
| `T_ArmDown` | 3-second on-delay timer. |
| `T_Grip` | 2-second on-delay timer. |
| `T_Fault` | 5-second position timeout timer. |

## Project files

- **[Open the project export](palletising-system-revision-216.scan-cycle.json)** – revision 216, containing the full 18-rung routine.
- [Sequence of operation](docs/sequence-of-operation.md)
- [Ladder logic reference](docs/ladder-logic-reference.md)
- [I/O and tag reference](docs/io-and-tag-reference.md)

## Engineering notes and scope

- The routine is a **simulation project** in Scan Cycle Labs, not a native Siemens TIA Portal or CODESYS project archive.
- The export contains the ladder routine and symbolic tags. It does not contain configured physical I/O links or an HMI configuration.
- `Sensor_Position` is used as a position-feedback signal in the logic. The export does not establish a physical sensor wiring arrangement.
- The ladder routine implements a timed, step-based arm/gripper sequence with position supervision, fault reset and stop-state clearing. It should not be described as a complete industrial palletising cell with verified physical robot integration.
- The E-stop logic shown here is a software permissive in the simulation; it is not a substitute for a certified, hardwired safety circuit.

## Author

Monika Ashlee S.
