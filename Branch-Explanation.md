Location of ORB_SLAM2:  
```
/home/yisha/Workspace/VO/ORB_SLAM2  
```

ROS version location:  
```
/home/yisha/Workspace/VO/ORB_SLAM2/Examples/ROS/ORB_SLAM2  
```

To run ROS version, add the directory to ros path by:
```
source run/set_path.sh
```
in the ROS version location. 


## Master
I have no idea what's on master... `:(`  
But I'm pretty sure this is the version that run on my PC for the IMR, not intended for the desktop in the lab.
To run master (if you can), just run the excutable in the `run` folder in the ROS version location:
```
./mono.sh
```
Or to run the ORB_SLAM system on the snake, do:
```
./mono_snake.sh
```
Modify the `yaml` file if needed.

## desktop
Two versions are working:  

```
roslaunch ORB_SLAM2	Mono_standalone.launch
```
This will run the system as a standalone version, by subscribing topic of `/camera/image_raw`.  

The second version is:
```
roslaunch ORB_SLAM2	Mono_gazebo.launch
```
This will run the system by taking input from multiple cameras. In my case, it is taking input from the left and right camera in the gazebo simulation environment.

## Stencil_Map
This version does not work very well. It is intended to take the input of Sencil LIDAR pose and reproject the visual feature points to create an initial map for the environment.  
The version that is tested to run correctly, though does not perferm full functionality, is the one with the commit `stencil pose input stable version`. If you need, `revert` to this commit and see the output.  
Run with the following command in the ROS version direction:
```
./mono.sh
```

## LIDAR_init
This version works by takint the input of Sentil pose to initialize the system, which will create a stable scale for the system. Otherwise, ORB_SLAM will randomly create a scale and follow all the way along.  
Run by `./mono.sh` same as the previous explanations.  

## Map_saving
Run this by `./mono.sh` as well.  
This version saves the `Map` created in the system with `boost` serialization functions.  
The **saving** functions works OK by the **load** function does not work. Therefore I cannot verify the correctness of the saving function.  
The map is created in the `Map/map.txt` from the root directory of ORB_SLAM2.  
