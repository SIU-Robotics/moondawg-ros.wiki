# This is a guide to setting up auto-start on boot for the robot (or anything else)

## Prerequisites
- ROS2 Humble must be installed
- The user must be named nasa (change if needed)
- The repository is cloned into ~/moondawg-ros

## Steps
1. Create a script in the fodler  directory called `run_moondawg.sh`
```bash
#!/bin/bash

source /opt/ros/humble/setup.bash
source /home/nasa/moondawg-ros/install/setup.bash
ros2 launch moondawg moondawg.launch.py
```
2. Make the script executable
```bash
chmod +x run_moondawg.sh
```
3. Create a new file as root in the folder `/etc/systemd/system/moondawg.service` and put the following content:
```bash
[Unit]
Description=Starting ROS on startup
After=network.target

[Service]
ExecStart=/home/nasa/run_moondawg.sh
User=nasa
WorkingDirectory=/home/nasa/
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
4. Run the following commands to activate it:
```bash

sudo systemctl daemon-reload
sudo systemctl enable moondawg.service
sudo systemctl start moondawg.service
```