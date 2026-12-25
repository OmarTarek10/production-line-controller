# Production line controller

Software for a small production line that three of us designed, simulated and built. A feeder pushes out a box, a conveyor carries it, and a robot picks it up with a suction cup and packs it.

| Designed | Built |
| --- | --- |
| ![Render of the line](images/line.webp) | ![The finished robot](images/robot-built.webp) |

| Folder | What it does |
| --- | --- |
| `control-mcu/` | Runs the motors, sensors, feeder and suction cup with FreeRTOS on an Arduino |
| `interface-mcu/` | Receives the line's status over Ethernet, shows it on an LCD and passes it to the PC |
| `desktop-app/` | C++ and Qt app that shows what the line is doing |

`desktop-app/SerialPort.cpp` is by Manash Kumar Mandal, under the MIT licence. Team project at Ain Shams University, 2022.
