This page explains the data structures used in the ORB-SLAM.

## Frame
Details in *Frame.h* and *Frame.cc*  
`Frame` stores the information of each frame the camera captures.
### Variables
Key variables each `Frame` contains:  
  * **Camera Intrinsics**: fx, fy, cx, cy, distortion coefficients
  * **Stereo parameters** (if not mono): Stereo baseline multiplied by fx, Stereo baseline in meters
  * **Threshold**: Threshold for close/far points. Far points are inserted as in the monocular case from 2 views.
  * **Number of KeyPoints**
  * **Keypoints in grid**: Keypoints are assigned to cells
  * **Descriptors**: Descriptors associated to keypoints

## Key Frame

## Map Point

## Map