# Ladder Logic Reference – 18 Rungs

The MainRoutine contains 18 enabled ladder rungs and 61 instructions as displayed in the project recording. The following notes describe the exported revision 216 logic.

| Rung | Instruction sequence | Interpretation |
|---:|---|---|
| 0 | `XIC Start_Button` · `XIO E_Stop` · `XIC Step_Idle` · `OTL Step_ArmDown` | Latches the arm-down step on a valid start request from idle. |
| 1 | `XIC Step_ArmDown` · `OTU Step_Idle` | Clears the idle state after the arm-down step is latched. |
| 2 | `XIC Step_ArmDown` · `XIO E_Stop` · `OTE Arm_Down` | Commands arm-down movement with E-stop permissive. |
| 3 | `XIC Step_ArmDown` · `TON T_ArmDown` | Starts the 3 s arm-down timer. |
| 4 | `XIC T_ArmDown.DN` · `OTL Step_Grip` · `OTU Step_ArmDown` | Advances from arm-down to grip. |
| 5 | `XIC Step_Grip` · `XIO E_Stop` · `OTE Gripper_Close` | Commands gripper closing. |
| 6 | `XIC Step_Grip` · `TON T_Grip` | Starts the 2 s grip timer. |
| 7 | `XIC T_Grip.DN` · parallel `OTL Step_Extend` / `OTU Step_Grip` | Advances from grip to extension. |
| 8 | `XIC Step_Extend` · `XIO E_Stop` · `XIO Fault` · `OTE Arm_Extend` | Commands extension only when E-stop and fault permissives are clear. |
| 9 | `XIC Step_Extend` · `XIO Sensor_Position` · `TON T_Fault` | Runs the 5 s timeout while position feedback is absent. |
| 10 | `XIC T_Fault.DN` · `XIO Sensor_Position` · `OTE Fault` | Sets the fault output if position is still absent after timeout. |
| 11 | `XIC Fault` · `XIC Reset_Button` · `XIO E_Stop` · parallel reset coils | Clears step states and fault; latches idle. |
| 12 | `XIC Step_Extend` · `XIC Sensor_Position` · `OTL Step_ArmUp` | Advances to arm-up when position feedback is present. |
| 13 | `XIC Step_ArmUp` · `OTU Step_Extend` | Clears extension step. |
| 14 | `XIC Step_ArmUp` · `XIO E_Stop` · `OTE Arm_Up` | Commands arm-up movement with E-stop permissive. |
| 15 | `XIC Step_ArmUp` · `XIO E_Stop` · `OTU Gripper_Close` | Releases the gripper command during arm-up. |
| 16 | `XIC Step_ArmUp` · parallel `OTL Step_Idle` / `OTU Step_ArmUp` | Returns the sequence to idle. |
| 17 | `XIC Stop_Button` · parallel `OTU` step coils | Clears the sequence-step states on stop. |

## Instruction notes

- `XIC` (Examine If Closed) is true when the referenced Boolean tag is ON.
- `XIO` (Examine If Open) is true when the referenced Boolean tag is OFF.
- `OTE` (Output Energize) follows the rung's true/false state on each scan.
- `OTL` (Output Latch) sets a bit and retains it until an `OTU` clears it.
- `OTU` (Output Unlatch) clears a latched bit.
- `TON` is a non-retentive on-delay timer. Its `.DN` member is used to trigger the next sequence step.

## Timer presets

| Timer | Preset | Purpose |
|---|---:|---|
| `T_ArmDown` | 3,000 ms | Arm-down stage timing |
| `T_Grip` | 2,000 ms | Grip stage timing |
| `T_Fault` | 5,000 ms | Position feedback timeout |

## Important interpretation

The sequence is implemented using latched step bits rather than a single numeric state variable. The timer done bits trigger transitions between steps. `Sensor_Position` is used both to stop the fault timer condition and to advance the sequence to arm-up.
