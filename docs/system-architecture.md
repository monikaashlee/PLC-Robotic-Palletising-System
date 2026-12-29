# System Architecture

## 1. Overview

The PLC Robotic Palletising System represents a ladder-logic-based material-handling workflow. The control logic handles system activation, box detection, size classification, rejection decisions and pick confirmation.

## 2. Architecture

The system is organised into three functional stages:

### Input Layer
The PLC logic uses the following input and status signals:

- Start and Stop pushbuttons
- Emergency-stop status
- Box detection status
- Small, medium and large box classification flags
- Motor overload status
- Robot fault status
- Gripper feedback

### Processing Layer – PLC Controller

The MainProgram executes the MainRoutine using Ladder Logic.

The controller performs:

- System start/stop control
- Fault and safety permissive checking
- Box classification evaluation
- Rejection flag generation
- Pick-command generation
- Pick-completion confirmation

### Output and Status Layer

The routine generates the following control flags:

- `system_running`
- `Reject_Box`
- `Pick_Command`
- `Pick_Complete`

These signals represent the decisions and status outputs of the implemented ladder routine.

## 3. Functional Signal Flow

1. The Start_PB signal initiates system operation when the required permissives are satisfied.
2. Stop_PB, Estop, motor_overload and Robot_Fault are checked as stop or fault conditions.
3. When a box is detected, the classification flags are evaluated.
4. If none of the three classification flags is active, Reject_Box is activated.
5. If a classification flag is active, Pick_Command is generated.
6. When gripper_ok is active along with the running state and pick command, Pick_Complete is activated.

## 4. Control Design Considerations

- Stop and fault conditions are included in the system-running logic.
- Classification conditions distinguish accepted and unclassified boxes.
- Gripper feedback is used instead of assuming that a pick command automatically means a successful pick.
- The ladder routine separates system control, rejection, pick generation and pick confirmation into individual rungs.

## 5. Current Functional Scope

The current implementation covers selected control functions for a palletising workflow. Placement sequencing, complete robot motion control, HMI configuration and physical I/O integration are not implemented in the current four-rung export.
