# PLC Robotic Palletising System

A ladder-logic PLC simulation project representing selected control functions for a robotic palletising and material-handling workflow.

## Project file

- `robotic-palletising-system.json` — Scan Cycle Labs project export (revision 86).

## Environment and configuration

- **Project format:** Scan Cycle Labs project interchange JSON
- **Program:** MainProgram
- **Routine:** MainRoutine
- **Programming language:** Ladder Logic
- **Scan mode:** Classic
- **Configured scan time:** 20 ms
- **PLC tags:** 32

## Control concepts represented

The project defines tags for:
- Start/stop and system-running status
- Emergency stop and motor/robot fault conditions
- Box detection and small, medium and large box classification
- Conveyor and infeed motor control
- Robot activity, pick position and place position
- Gripper command and gripper status
- Pick/place command and completion flags
- Reject handling and pallet/layer counters

The ladder routine contains four enabled rungs. Refer to the project file for the exact implemented conditions and outputs. A tag declaration alone does not establish that its associated function is fully implemented.

## Scope and accuracy

This repository contains a Scan Cycle Labs simulation export. It is **not** a native Siemens TIA Portal or CODESYS project archive, and it should not be represented as the original project files from an internship or as evidence of a physical industrial robot deployment.

The project is shared for learning, review and discussion of PLC tags and ladder-logic structure.

## How to inspect

Open the JSON file in a text editor or import it into a compatible Scan Cycle Labs environment, if supported by your version.

## Author

Monika Ashlee S.
