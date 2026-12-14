# 3D_Printed_Dual_Axis_Solar_Tracker
An Arduino-based dual-axis solar tracking system using LDR sensors, servo motors, and a 3D-printed mechanical structure to automatically orient a solar panel toward brighter light.
This is the most important file. It explains the project to anyone visiting your GitHub page.
:::writing{variant="document" id="72419"}
# 3D Printed Dual Axis Solar Tracker

An Arduino-based solar tracking system that automatically adjusts its orientation according to the direction of brighter sunlight using LDR sensors and servo motors.

## Project Overview

This project was developed as part of the Skill Internship Program (SIP) at Madhav Institute of Technology and Science (MITS), Gwalior, during July–December 2025.

The main objective was to develop a dual-axis solar tracker using an Arduino UNO, four Light Dependent Resistors (LDRs), two servo motors, and a 3D-printed mechanical structure.

The system compares light intensity readings from different directions and moves the tracker to orient it toward the brighter light source.

## Features

- Dual-axis movement: horizontal and vertical tracking.
- Four LDR sensors to detect differences in light intensity.
- Arduino UNO for sensor processing and motor control.
- Two servo motors for directional movement.
- 3D-printed mechanical components made using PETG.
- Prototype testing using a torch and natural sunlight.

## Components Used

| Component | Purpose |
|---|---|
| Arduino UNO | Main controller |
| 4 LDR sensors | Detect light intensity |
| 2 Servo motors | Control horizontal and vertical movement |
| Breadboard | Circuit connections |
| Jumper wires | Electrical connections |
| Resistors | LDR voltage-divider circuits |
| 3D-printed PETG parts | Mechanical structure |

## Working Principle

1. Four LDR sensors measure light intensity from different directions.
2. The Arduino reads the sensor values.
3. The readings are compared to calculate the difference in light intensity.
4. If the difference exceeds the programmed tolerance, the servo motors adjust the tracker.
5. This process repeats so that the structure keeps moving toward the brighter direction.

## Technologies and Tools

- Arduino Programming (C/C++)
- Arduino UNO
- LDR Sensors
- Servo Motors
- SolidWorks
- 3D Printing (PETG)

## Repository Structure

```text
3D-Printed-Dual-Axis-Solar-Tracker/
│
├── Arduino/
│   └── solar_tracker.ino
│
├── Documentation/
│   └── project_report.pdf
│
├── Presentation/
│   └── project_presentation.pdf
│
├── Images/
│   ├── prototype.jpg
│   ├── hardware_setup.jpg
│   └── 3d_printed_parts.jpg
│
├── README.md
└── LICENSE
```

## Testing

The prototype was tested using a torch indoors and natural sunlight outdoors. The tracker was observed rotating toward the brighter light direction.

## Team Members

- Naman Joshi
- Saksham Tundele
- Prince Malviya
- Anurag Soni

## Project Guide

**Dr. Neeraj Mishra**  
Assistant Professor, Centre for AI  
MITS, Gwalior

## Learning Outcomes

Through this project, we gained practical experience in:

- Arduino programming and embedded systems.
- Sensor interfacing and reading analog values.
- Servo motor control.
- 3D modelling and printing.
- Hardware integration, testing, and teamwork.

## Acknowledgement

We sincerely thank our project guide, Dr. Neeraj Mishra, and MITS Gwalior for their guidance and support throughout this project.

---

**Project:** 3D Printed Dual Axis Solar Tracker  
**Institution:** MITS, Gwalior  
**Duration:** July–December 2025

:::
