This page explains the data structures used in the ORB-SLAM.

## Frame
Details in *Frame.h* and *Frame.cc*  
`Frame` stores the information of each frame the camera captures.
### Variables
Key variables each `Frame` contains:  
  * **Camera Intrinsics**: fx, fy, cx, cy, distortion coefficients
  * **Stereo parameters** (if not mono): Stereo baseline multiplied by fx, Stereo baseline in meters
  * **Threshold**: Threshold for close/far points. Far points are inserted as in the monocular case from 2 views.
  * **Keypoints**: Distorted and undistorted, keypoints are assigned to cells(grid)
  * **Map Points**: MapPoints associated to keypoints
  * **Descriptors**: Descriptors associated to keypoints
  * **Camera Pose**  
  * **Time Stamp**


## Key Frame
Details in *KeyFrame.h* and *KeyFrame.cc*


`KeyFrame` is selected from `Frame` with the criteria:  
  1. More  than  20  frames  must  have  passed  from  the  last global relocalization  
  2. Local  mapping  is  idle,  or  more  than  20  frames  have passed from last keyframe insertion  
  3. Tracking points > 50  
  4. Tracks < 90% reference `KeyFrame` points

### Variables
Key variables each `keyframe` contains, other than in `Frame`:
  * **Tracking variables**: KeyFrame fusing, tracking references, explained in [General Algorithm](General-Algorithm)  
  * **Local mapping variables**  
  * **Spanning Tree variables**: Loop and edges, parent and childrens  
  * **Scale**: Relative scaling factors  


## Map Point
Details in *MapPoint.h* and *MapPoint.cc*  
`MapPoint` is the 3d-reconstructed feature points.  
### Variables
Key variables each `MapPoint` contains:
  * **3d Position**: In world coordinate  
  * **Observations**: KeyFrames and index of those that can observe the MapPoint  
  * **View Direction**: Unit vector, the rays that join the point with the optical center of the keyframes that observe it
  * **Descriptor**: The ORB descriptor those  hamming  distance  is minimum with respect to all other associated descriptors in the keyframes in which the point is observed
  * **Reference KeyFrame**  
  * **Min/Max Distance**: Min/max distances the MapPoint is observed  

## Map