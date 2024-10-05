1. Make the script
2. In terminal, type `touch ~/run_moondawg.sh`
3. Then, type `nano ~/run_moondawg.sh`
4. Paste in the following code and then save
```
#!/bin/bash

source /opt/ros/humble/setup.bash
source ~/moondawg-ros/install/setup.bash
bash -c "ros2 launch moondawg moondawg.launch.py; exec bash"
```

5. Navigate to the location and make the script executable by running `chmod +x ~/run_moondawg.sh`
