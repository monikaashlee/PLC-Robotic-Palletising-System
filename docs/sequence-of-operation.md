# Sequence of Operation

## 1. Idle and start request
The sequence begins in `Step_Idle`. Rung 0 checks `Start_Button`, a clear `E_Stop` status and `Step_Idle`. When these conditions are true, `Step_ArmDown` is latched. Rung 1 then clears `Step_Idle` when `Step_ArmDown` becomes active.

## 2. Arm-down stage
Rung 2 energises `Arm_Down` while `Step_ArmDown` is active and `E_Stop` is clear. Rung 3 runs the `T_ArmDown` on-delay timer with a 3,000 ms preset. When the timer's done bit becomes true, rung 4 latches `Step_Grip` and unlatches `Step_ArmDown`.

## 3. Grip stage
Rung 5 energises `Gripper_Close` while `Step_Grip` is active and `E_Stop` is clear. Rung 6 runs `T_Grip` with a 2,000 ms preset. Rung 7 uses the timer done bit to latch `Step_Extend` and unlatch `Step_Grip`.

## 4. Extension and position supervision
Rung 8 energises `Arm_Extend` while `Step_Extend` is active, `E_Stop` is clear and `Fault` is inactive. Rung 9 runs `T_Fault` with a 5,000 ms preset while the arm is extending and `Sensor_Position` remains inactive. Rung 10 sets `Fault` if the timer is done and the position sensor is still inactive.

## 5. Position reached and arm-up
Rung 12 latches `Step_ArmUp` when `Step_Extend` and `Sensor_Position` are both true. Rung 13 clears `Step_Extend`. Rung 14 energises `Arm_Up` when `Step_ArmUp` is active and `E_Stop` is clear.

## 6. Gripper release and return to idle
Rung 15 unlatches `Gripper_Close` during the arm-up step when the E-stop permissive is clear. Rung 16 latches `Step_Idle` and unlatches `Step_ArmUp`, returning the sequence to idle.

## 7. Fault reset
Rung 11 requires `Fault`, `Reset_Button` and a clear `E_Stop`. When these conditions are met, it clears the sequence-step bits and `Fault`, and latches `Step_Idle`.

## 8. Stop handling
Rung 17 uses `Stop_Button` to clear the sequence-step bits, including `Step_Idle`. The rung does not itself implement a separate safety-rated stop circuit.
