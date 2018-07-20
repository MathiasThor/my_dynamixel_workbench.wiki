To control MORF you will first of all need to power op the onboard NUC-PC. To do this plug in the power jack into the NUC-PCand **AFTERWARDS** the battery to the power boards. Then press the black button and wait for the NUC-PC to power up. The NUC-PC is ready when you can see its wireless network called "morf-onepc". The password for this network is _morf1234_. 

The _dynamixel_ros_driver_ will start at boot, and make the joints stiff. **Please make sure that the CF/shoulder joints are in a horizontal configuration, as it in a vertical one will try to move into itself**. 

The _dynamixel_ros_driver_ will be publishing the following topics:
* joint ID's
* joint Positions
* joint Velocities
* joint Torques
* joint Error States
and subscribe to multi_joint_commands. If you want to control the motor you can publish to this topic using the following format:
```{r, engine='bash', count_lines}
Float array: [ID_1, ID_1_DESIRED_POSITION_IN_RAD, ID_2 ID_2_DESIRED_POSITION_IN_RAD, ..., ID_N ID_N_DESIRED_POSITION_IN_RAD]
```
Note that the desired positions are in radians and that the sign of the position tells the motor which way to rotate.

It is also possible to connect a PS3 joystick to the NUC-PC. Just press the ps button on the joystick (you might need to press it multiple times). If that does not work, then ssh into the NUC-PC (ssh morf-one@192.168.0.1) and run the following while the joystick is connected to the NUC-PC via cable:
```{r, engine='bash', count_lines}
sudo sixpair
```

When your laptop is connected to the wireless network of the NUC-PC it is possible to use the following commands to wirelessly control the NUC-PC. These commands, first of all, requires you to have ansible installed:
```{r, engine='bash', count_lines}
sudo apt install ansible
```
and the MORF playbook:
```{r, engine='bash', count_lines}
git clone git@gitlab.com:esrl/morfscripts.git
```

From inside the **Playbook** directory, you can run the following commands.
Note if you get an error stating that you do not have the right premissions run the following
```{r, engine='bash', count_lines}
ssh-copy-id morf-one@192.168.0.1
```

Start controller (runs your controller):
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_start.yml
```
Stop controller:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_controller_stop.yml
```
Transfer controller to robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_transfer_controller.yml
```
Start driver - automatically executed at boot (will make the joints stiff):
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_start.yml
```
Stop driver (will loosen the joints):
```{r, engine='bash', count_lines}
ansible-playbook -i inventory morf_driver_stop.yml
```
Transfer dynamixel workspaces (i.e. the driver) to the robot:
```{r, engine='bash', count_lines}
ansible-playbook -i inventory  morf_update_dynamixel.yml
```
To see raw log files on the robot first:
```{r, engine='bash', count_lines}
ssh morf-one@morf-onepc.local
```
then cd to Service you want to see:
```{r, engine='bash', count_lines}
cd ros-dynamixel-driver
```
and finally Run tail command to follow file:
```{r, engine='bash', count_lines}
tail -f log/main/current
```
Note: If noting is suddenly not written to the file(current), the file might have rotated. Stop the tail command, and start it again to follow the new file.