# CANopen Robot Control System

C++ firmware and Python tools for controlling a robotic manipulator through CANopen, developed for a bachelor's project at the Moscow Aviation Institute.

The system was used to pick white cubes from a conveyor using a camera and a vacuum gripper. Camera coordinates are converted to robot coordinates, and the controller coordinates the joint movements. The conveyor demonstration used a four-axis configuration.

![Robot, camera, and conveyor used for the pick-and-place task](docs/images/pick_and_place_demo.jpeg)

## Features

- CANopen communication with servo drives.
- Synchronized joint motion with speed and acceleration profiles.
- Six-axis inverse kinematics on the PC using Denavit-Hartenberg (DH) parameters and IKPy.
- Four-axis forward kinematics and geometric inverse kinematics on the STM32 microcontroller.
- PC command interface and GUI for manual control and calibration.
- Camera-to-robot coordinate calibration and conveyor integration.

![Control-system architecture](docs/images/system_architecture.png)

## Code

| Folder | Contents |
| --- | --- |
| [CANCrusher](CANCrusher/) | Controller firmware: [main loop](CANCrusher/CANCrusher.ino), [motion control](CANCrusher/MoveControllerBase.cpp), and [CANopen communication](CANCrusher/CanOpen.cpp). |
| [Movement](Movement/) | Python serial client, kinematics, coordinate transforms, and motion examples. |
| [Vision](Vision/) | Camera calibration and object detection. |
| [Application scripts](%D0%9F%D1%80%D0%B8%D0%BA%D0%BB%D0%B0%D0%B4%D0%BD%D0%B0%D1%8F%20%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B0/) | Robot-calibration GUI and conveyor integration. |
| [Documents](%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B/) | Manuals, calculations, and calibration notes, mainly in Russian. |

## Kinematics check

Forward-kinematics calculations for the **six-axis robot** were compared with the CAD model: **0.63 mm** mean position difference, **0.8 mm** maximum, and **0.11 mm** standard deviation.

## Setup notes

Motor parameters, serial ports, model paths, and calibration files need to be set for the hardware being used.

- The current [RobotConstants.h](CANCrusher/RobotConstants.h) sets `AXES_COUNT = 1`, while the Cartesian solver uses four axes. These settings need to match before running Cartesian moves.
- Some example scripts depend on `parser.py`, `camera_gui`, and `config.ini` from the original setup. Their imports and paths need to be updated before use.

## Used libraries

- [STM32_CAN](https://github.com/pazi88/STM32_CAN) - CAN bus communication on STM32.
- [pySerial](https://github.com/pyserial/pyserial) - serial communication between the PC and controller.
- [NumPy](https://github.com/numpy/numpy) - numerical calculations and coordinate transforms.
- [OpenCV](https://github.com/opencv/opencv) - camera calibration and image processing.
- [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) - object detection.
- [IKPy](https://github.com/Phylliade/ikpy) - kinematics using URDF robot models.
- [MeshCat](https://github.com/meshcat-dev/meshcat-python) - 3D robot visualization.
- [urchin](https://github.com/fishbotics/urchin) - loading and working with URDF models.

## Documentation

- [Project presentation (PDF)](docs/Bachelors_Project_Highlights.pdf)
- [Robot operation and calibration manual (Russian)](%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B/%D0%A0%D1%83%D0%BA%D0%BE%D0%B4%D0%BE%D0%B2%D1%81%D1%82%D0%B2%D0%BE_%D0%9F%D0%9E_%D0%A0%D0%BE%D0%B1%D0%BE%D1%82%D0%B0_%D0%BC%D0%B0%D0%BD%D0%B8%D0%BF%D1%83%D0%BB%D1%8F%D1%82%D0%BE%D1%80%D0%B0.docx)
- [Camera-calibration notes (Russian)](%D0%94%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B/%D0%A2%D0%BE%D1%87%D0%BD%D0%BE%D1%81%D1%82%D1%8C_%D0%BA%D0%B0%D0%BC%D0%B5%D1%80%D1%8B.docx)
- [Firmware file guide (Russian)](CANCrusher/FILE_DESCRIPTIONS.md)
