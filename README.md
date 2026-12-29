# PLC Robotic Palletising System

A ladder-logic PLC simulation illustrating selected control functions for a robotic palletising and material-handling workflow.

## Project Overview

This project represents selected PLC control functions for a material-handling system involving box detection, size classification, rejection logic and robotic pick confirmation.

**Project environment:** Scan Cycle Labs  
**Programming language:** Ladder Logic  
**Program:** MainProgram  
**Routine:** MainRoutine  
**Scan mode:** Classic  
**Configured scan time:** 20 ms  
**Enabled ladder rungs:** 4

## System Workflow

1. The system receives a start command and checks stop and fault conditions.
2. A detected box is evaluated using its size-classification flags.
3. Boxes without an active size classification are marked for rejection.
4. Classified boxes generate a pick command.
5. Gripper feedback is used to confirm the pick operation.

## Ladder Logic Implementation

### Rung 0 – System Start/Stop Control
- Checks the Start_PB input or the existing system_running state.
- Uses Stop_PB, Estop, motor_overload and Robot_Fault as permissive conditions.
- Controls the system_running output.

### Rung 1 – Box Rejection Logic
- Requires system_running and box_detected.
- Checks that small_box, medium_box and large_box are all inactive.
- Activates Reject_Box when no classification is present.

### Rung 2 – Pick Command Generation
- Requires system_running and box_detected.
- Checks for an active small_box, medium_box or large_box classification.
- Activates Pick_Command when a detected box has an active classification.

### Rung 3 – Pick Completion
- Requires system_running, Pick_Command and gripper_ok.
- Activates Pick_Complete to indicate successful pick confirmation.

## Important PLC Tags

| Tag | Function |
|---|---|
| Start_PB | Start pushbutton |
| Stop_PB | Stop pushbutton |
| Estop | Emergency stop status |
| motor_overload | Motor fault status |
| Robot_Fault | Robot fault status |
| system_running | System operating state |
| box_detected | Box detection status |
| small_box | Small box classification |
| medium_box | Medium box classification |
| large_box | Large box classification |
| Reject_Box | Box rejection flag |
| Pick_Command | Pick request |
| gripper_ok | Gripper status feedback |
| Pick_Complete | Pick confirmation |

## Project Screenshots

The following screenshots are captured from the PLC project recording and show the programming environment and ladder logic implementation.

### PLC Programming Environment

![PLC project programming environment](docs/images/project_video2_23s.png)

### Ladder Logic Implementation

![PLC ladder logic implementation](docs/images/project_video2_34s.png)

### Additional Ladder Logic View

![PLC ladder logic additional view](docs/images/project_video3_00s.png)

### Project Tags and Logic

![PLC project tags and logic](docs/images/project_video3_11s.png)

## Implementation Scope

The current project implements system-running control, unclassified-box rejection, pick-command generation and pick confirmation.

Although additional tags are declared for conveyor control, robot positioning, placement and pallet counters, the current four-rung routine does not implement a complete pick-and-place cycle. The export also does not contain an HMI configuration or configured I/O links.

## Project File

`robotic-palletising-system.json` – Scan Cycle Labs project export, revision 86.

**Note:** This is a Scan Cycle Labs simulation export.
## Author

Monika Ashlee S.
