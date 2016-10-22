## 1. Some Previous Steps

1. Enable the LCAS package repositories:
  1. Add the LCAS public key to verify packages: 

     ```curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -```
  1. Add the LCAS repository: 

     ```sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release```
  1. update your index: 

     ```sudo apt-get update```
  1. Install the package "uol_cmp3641m" which will install all required packages: 

     ```sudo apt-get install ros-indigo-turtlebot-gazebo```

## 2. Launch Simulation

  1. Define `TURTLEBOT_GAZEBO_WORLD_FILE`:

    ```export TURTLEBOT_GAZEBO_WORLD_FILE=/opt/ros/indigo/share/turtlebot_gazebo/empty.world```

  1. Lanzar la simulación:

    ```roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find turtlebot_gazebo)/worlds/empty.world```

  1. Lanzar RVIZ:

    ```roslaunch turtlebot_rviz_launchers view_robot.launch```

  1. Mover el robot con teclado:

    ```roslaunch kobuki_keyop keyop.launch```
