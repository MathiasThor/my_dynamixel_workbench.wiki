This guide assumes that you are running Ubuntu 18 and that you want to control dynamixel XM-430 servos using the U2D2.

## 1) SET USB LATENCY
Start by setting the USB latency on the NUC for fast communication. This can be done by running the following command:
```{r, engine='bash', count_lines}
sudo usermod -aG dialout $USER && echo 1 | sudo tee /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```
You can check it by running the following:
```{r, engine='bash', count_lines}
cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```
## 2) Install dependencies
The following dependencies need to be installed on the nuc.
### 2.1) ROS
To install ROS melodic on ubuntu 18 run the following commands:
```{r, engine='bash', count_lines}
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
```{r, engine='bash', count_lines}
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```
```{r, engine='bash', count_lines}
sudo apt-get update
```
```{r, engine='bash', count_lines}
sudo apt-get install ros-melodic-desktop-full
```
### 2.2) Dynamixel SDK and ROS Controller
Run the following commands to install the remaining dependencies:
```{r, engine='bash', count_lines}
sudo apt-get install -y git cmake python-tempita python-catkin-tools python-lxml xsltproc qt4-qmake libqt4-dev libqscintilla2-dev
```
Run the following to install the Dynamixel Workbench used for communicating with the servos through ROS:
```{r, engine='bash', count_lines}
sudo apt-get install ros-melodic-dynamixel-sdk
```
```{r, engine='bash', count_lines}
mkdir ~/catkin_ws && cd ~/catkin_ws
```
```{r, engine='bash', count_lines}
mkdir src && cd src
```
```{r, engine='bash', count_lines}
git clone https://github.com/MathiasThor/my_dynamixel_workbench.git
git clone https://github.com/MathiasThor/dynamixel-workbench.git
git clone https://github.com/ROBOTIS-GIT/dynamixel-workbench-msgs.git
git clone https://github.com/stonier/qt_ros
```
```{r, engine='bash', count_lines}
cd dynamixel-workbench-msgs && git checkout f91ae7dbd5d368a3121ca5bb901771b2e6471c01
```
```{r, engine='bash', count_lines}
source /opt/ros/melodic/setup.bash
source /home/$USER/catkin_ws/devel/setup.sh
```
In order to add the above command to your .bashrc use the following command:
```{r, engine='bash', count_lines}
gedit ~/.bashrc
```
and add the following in the end of the file:
```{r, engine='bash', count_lines}
source /opt/ros/melodic/setup.bash
source /home/$USER/catkin_ws/devel/setup.sh
```
Finally, compile the dynamixel ros controller:
```{r, engine='bash', count_lines}
cd ../.. && catkin_make
```
## 3) Setup automatic startup (not required)
Now open rc-local.service using the following command:
```{r, engine='bash', count_lines}
sudo nano /etc/systemd/system/rc-local.service
```
and add the following:
```{r, engine='bash', count_lines}
[Unit]
Description=/etc/rc.local Compatibility
ConditionPathExists=/etc/rc.local

[Service]
Type=forking
ExecStart=/etc/rc.local start
TimeoutSec=0
StandardOutput=tty
RemainAfterExit=yes
SysVStartPriority=99

[Install]
WantedBy=multi-user.target
```
Now make the rc.local file:
```{r, engine='bash', count_lines}
printf '%s\n' '#!/bin/bash -e' 'exit 0' | sudo tee -a /etc/rc.local
```
```{r, engine='bash', count_lines}
sudo chmod +x /etc/rc.local
```
```{r, engine='bash', count_lines}
sudo systemctl enable rc-local
```
```{r, engine='bash', count_lines}
sudo systemctl start rc-local.service
```
Run the following to check that it is running:
```{r, engine='bash', count_lines}
sudo systemctl status rc-local.service
```
Then write the following in rc.local file:
```{r, engine='bash', count_lines}
#!/bin/bash
sudo chmod a+rw /dev/ttyUSB0
exit 0
```
To automatically start the Dynamixel ROS Controller on boot press **ALT+F2** and type **gnome-session-properties**. Then press add new and fill the fields as follows:

Name:
```{r, engine='bash', count_lines} 
DynamixelRosNode
```
Command: 
```{r, engine='bash', count_lines} 
gnome-terminal --window-with-profile=Unnamed -e 'bash -c "sleep 15s && source /home/${USER}/catkin_ws/devel/setup.bash && sleep 15s && roslaunch my_dynamixel_workbench_tutorial multiple_motor_test.launch"'
```
Then reebot your system:
```{r, engine='bash', count_lines}
sudo reboot
```
At restart the dynamixel ros node will start after **30 seconds**. It will create two topics, one for giving commands and one for reciveing feedback (position, velocity, torque, etc.).

## VNC server
To install VNC on the onboard NUC computer follow this guide: 
```{r, engine='bash', count_lines
https://linuxconfig.org/vnc-server-on-ubuntu-18-04-bionic-beaver-linux 
```
![bitmoji](https://render.bitstrips.com/v2/cpanel/c0c6b631-0229-4042-80f0-140dd391f73a-20ec22bc-5fe2-4596-aab9-58b8d5de5ce9-v1.png?transparent=1&palette=1&width=246)

