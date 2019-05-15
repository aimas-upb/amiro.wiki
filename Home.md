Welcome to the amiro wiki!

roscore

Start Lidar:
- ssh pi@192.168.0.175 / ssh pi@raspberrypi.local
- pass 41m45
- ros_catkin_ws/open_lidar.sh
- leave open

Stop Autonomous Life + Raise Robot

On Local machine:
- ~/catkin_ws/run_saved_slam.sh
- ~/catkin_ws/run_navigation.sh

Start environment:
- ssh pi@192.168.0.180 
- pass:sparc
- ./opener/setupgpio.sh
- leave open

On Local machine:
- ~/workspace/amiro/amiro/start.sh
- ~/catkin_ws/run_bridge.sh
