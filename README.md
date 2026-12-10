# AI-Based Visual Navigation and Obstacle Intelligence for Autonomous Robots

## Project Overview

AI-Based Visual Navigation and Obstacle Intelligence for Autonomous Robots is a B.Tech engineering project focused on developing an autonomous mobile robot capable of understanding its surroundings, identifying obstacles and navigating through controlled indoor environments.

The system combines computer vision, object detection, obstacle-risk evaluation and graph-based path planning to support intelligent navigation.

The project follows a software-heavy development approach, with a physical robot prototype planned for demonstration.

## Project Objectives

- Develop a vision-based environment perception system.
- Detect and track relevant objects using lightweight computer vision models.
- Identify and evaluate potential obstacles.
- Represent the known indoor environment using a 2D occupancy grid.
- Calculate collision-free paths using the A\* algorithm.
- Compare A\* performance with Dijkstra's algorithm.
- Integrate high-level navigation with low-level robot motor control.
- Develop a dashboard for monitoring and demonstrating system operation.
- Evaluate the system through software tests and controlled physical experiments.

## Approved Technology Stack

| Area | Technology |
| --- | --- |
| Programming language | Python |
| Image processing | OpenCV |
| Object detection | Lightweight pretrained YOLO |
| Object tracking | Lightweight tracking approach |
| Obstacle intelligence | Custom Python risk-evaluation algorithm |
| Environment representation | 2D occupancy grid |
| Primary path planning | A\* |
| Comparison algorithm | Dijkstra |
| Dashboard | Streamlit |
| Embedded controller | ESP32 |
| Hardware communication | USB serial |
| Testing | Pytest |
| Version control | Git and GitHub |

## High-Level System Components

1. **Computer Vision and Perception:** Processes camera input and identifies relevant objects and environmental information.
2. **Object Detection and Tracking:** Uses lightweight pretrained detection and tracking approaches to identify and follow relevant objects across frames.
3. **Obstacle Intelligence:** Evaluates detected obstacles and assigns risk information to support navigation decisions.
4. **Environment Representation:** Represents the known indoor environment using a two-dimensional occupancy grid.
5. **Path Planning:** Uses A\* as the primary pathfinding algorithm and Dijkstra's algorithm for comparison.
6. **Embedded Robot Control:** Uses an ESP32 to manage low-level motor-control operations and communicate with the processing system through USB serial.
7. **Dashboard and Monitoring:** Uses Streamlit to present relevant navigation information and system status.
8. **Testing and Evaluation:** Uses Pytest and controlled experiments to evaluate individual components and integrated functionality.

## Team Structure

The project is being developed by a six-member engineering team.

| Member | Responsibility |
| --- | --- |
| Member 1 | Team Lead and System Architecture |
| Member 2 | AI and Computer Vision |
| Member 3 | Obstacle Intelligence and Navigation Algorithms |
| Member 4 | Hardware and Embedded Systems |
| Member 5 | Dashboard, Testing and Documentation |
| Member 6 | Responsibility to be confirmed |

## Hardware Verification Disclaimer

The project is currently in its pre-hardware development stage.

A Raspberry Pi is available, but its exact model, RAM configuration and accessory compatibility have not yet been fully verified.

The camera and other hardware components are subject to procurement and compatibility checks.

The proposed hardware direction includes:

- Raspberry Pi for processing where feasible.
- ESP32 for low-level motor control.
- Two-wheel differential-drive chassis.
- Dual motor driver.
- USB camera.
- Ultrasonic distance sensor.
- Suitable battery and regulated power arrangement.

Final hardware integration and component selection will depend on compatibility verification and the approved project budget.

The initial development scope targets controlled indoor environments with calibrated maps and known starting positions.

Full SLAM, unrestricted autonomous mapping and industrial-grade navigation are outside the guaranteed initial deliverables.
