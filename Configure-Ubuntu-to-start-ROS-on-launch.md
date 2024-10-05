1. Make the script
2. In terminal, type `touch ~/run_moondawg.sh`
3. Then, type `nano ~/run_moondawg.sh`
4. Paste in the following code and then save
```
#!/bin/bash

source /opt/ros/humble/setup.bash
cd /home/robotics/moondawg-ros
source install/setup.bash
gnome-terminal -- bash -c "ros2 launch moondawg moondawg.launch.py; exec bash"
```

5. Move the script into a good location (eg /home/<your_user_name>/moondawg-ros)
6. Navigate to the location and make the script executable by running `chmod +x run_moondawg.sh`

7. Press Alt+f2 and enter command `gnome-session-properties`
8. On the right, hit Add
9. Name the Startup Program Moondawg-Startup, and replace the command with the path to the script (eg `/home/<your_user_name>/moondawg-ros/run_moondawg.sh`) and hit add