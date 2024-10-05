Step 1:
Make the script
In terminal, type `touch run_moondawg.sh`
Then, type `nano run_moondawg.sh`
Paste in the following code and then save
`#!/bin/bash`

`source /opt/ros/humble/setup.bash`
`cd /home/robotics/moondawg-ros`
`colcon build`
`source install/setup.bash`
`gnome-terminal -- bash -c "ros2 launch moondawg moondawg.launch.py; exec bash"`


Step 2:
Move the script into a good location (eg /home/<your_user_name>/moondawg-ros)
Navigate to the location and make the script executable by running `chmod +x run_moondawg.sh`

Step 3:
Press Alt+f2 and enter command `gnome-session-properties`
On the right, hit Add
Name the Startup Program Moondawg-Startup, and replace the command with the path to the script (eg `/home/<your_user_name>/moondawg-ros/run_moondawg.sh`) and hit add