# Ladder Logic Explanation

## Overview

The PLC program consists of four ladder logic rungs in the MainRoutine. Each rung performs a specific control function related to system activation, box classification, rejection and pick confirmation.

## Rung 0 – System Start and Stop Logic

**Purpose:** Control the system-running state.

The rung uses:
- `Start_PB` as the start command.
- `system_running` as the seal-in contact.
- `Stop_PB`, `Estop`, `motor_overload` and `Robot_Fault` as stop or fault conditions.
- `system_running` as the output coil.

When the start pushbutton is activated and all stop/fault conditions are inactive, the system starts. The parallel `system_running` contact maintains the run state after the start button is released.

## Rung 1 – Rejection Logic

**Purpose:** Identify detected boxes without a valid size classification.

The rung checks:
- `system_running`
- `box_detected`
- `small_box`
- `medium_box`
- `large_box`

If the system is running, a box is detected, and none of the three size-classification flags is active, `Reject_Box` is energised.

## Rung 2 – Pick Command Logic

**Purpose:** Generate a pick request for a classified box.

The rung checks whether:
- The system is running.
- A box is detected.
- At least one of the size flags (`small_box`, `medium_box` or `large_box`) is active.

When these conditions are satisfied, `Pick_Command` is activated.

## Rung 3 – Pick Completion Logic

**Purpose:** Confirm the pick operation through gripper feedback.

The rung checks:
- `system_running`
- `Pick_Command`
- `gripper_ok`

When all three conditions are true, `Pick_Complete` is activated.

## Summary

| Rung | Function | Output |
|---|---|---|
| 0 | Start/stop and run-state control | `system_running` |
| 1 | Unclassified-box rejection | `Reject_Box` |
| 2 | Pick command generation | `Pick_Command` |
| 3 | Pick confirmation | `Pick_Complete` |
