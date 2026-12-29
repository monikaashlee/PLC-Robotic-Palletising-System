# Sequence of Operation

## 1. System Initialisation

The PLC executes the MainRoutine continuously using a classic scan cycle.

The system remains inactive until a valid start condition is received and the stop and fault permissives are satisfied.

## 2. System Start

- The operator activates the Start_PB input.
- The system-running logic evaluates the start request.
- Stop_PB, Estop, motor_overload and Robot_Fault must remain inactive.
- When the conditions are satisfied, system_running is activated.

## 3. Box Detection and Classification

- The box_detected signal indicates the presence of a box.
- The classification flags identify the detected box as small, medium or large.
- The PLC evaluates these flags to determine the next control decision.

## 4. Rejection Decision

- The PLC checks whether any size-classification flag is active.
- If small_box, medium_box and large_box are all inactive while a box is detected and the system is running, Reject_Box is activated.

## 5. Pick Command Generation

- When a box is detected and at least one classification flag is active, Pick_Command is activated.
- The command represents a request for the picking operation.

## 6. Pick Completion Confirmation

- The PLC checks system_running, Pick_Command and gripper_ok.
- When all three conditions are true, Pick_Complete is activated.
- Gripper feedback provides confirmation for the pick-status logic.

## 7. Stop and Fault Conditions

The system-running logic includes the following conditions:

- Stop pushbutton activation
- Emergency-stop status
- Motor overload
- Robot fault

These conditions prevent the system-running output from remaining active while a stop or fault condition is present.

## 8. Implementation Boundary

The current ladder routine implements the system-running logic, rejection decision, pick-command generation and pick-completion confirmation.

A complete robot placement sequence, pallet-position tracking and full pick-and-place cycle are outside the current four-rung implementation.
