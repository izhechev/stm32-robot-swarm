# STM32 Robot Swarm

A team project using STM32 firmware to control a group of small robots. Each robot uses ultrasonic sensing to avoid obstacles and PID control for movement. An MQTT bridge connects the robots to a Node-RED dashboard.

- [Robot firmware](code/swarm_robot_v2/)
- [MQTT bridge](code/robot_dashboard_communicator/)
- [Node-RED dashboard flow](code/node-red/robot_dashboard_flow.json)
- [System report](doc/es_3_fc_system_report.pdf)

The firmware is intended to run on the team's robot hardware.

## Local Wi-Fi setup

Before building the MQTT bridge, copy `code/robot_dashboard_communicator/include/wifi_local.h.example` to `wifi_local.h` in the same folder and enter your network name and password there. Git ignores the local copy.
