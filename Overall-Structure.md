Regarding to the stucture diagram shown below:
![ORB SLAM System Overview](img/orb_slam_paper.png)
<div align="center"> System Overview (Taken from the <a href="http://webdiis.unizar.es/~raulmur/MurMontielTardosTRO15.pdf"> original paper </a>) </div>

# Tracking
### Extract ORB
In `ORBExtractor.cc`:
```cpp
ORBextractor() {
    resize_everything
    factor = 1.0f / scaleFactor;
    nDesiredFeaturesPerScale = nfeatures*(1 - factor)/(1 - pow(factor, nlevels));
    do_ORB_settings
}
```

### Intial Pose Estimation from last frame or Relocalisation
Detailed initialization process could be found in the [Monocular Initialization](Monocular-Initialization) process.

### Track Local Map
Detailed tracking process could be found in the [Monocular Tracking](Monocular-Tracking) process.

### New KeyFrame Decision
In `Tracking.cc`:
```cpp
NeedNewKeyFrame() {
    if(local_mapping_freezed)
        return false;

    if(frame_passed < threashold)
        return false;

    if(inlier_num < 0.25 * reference_keyframe_matches)
        return false;

    if(inlier_num > 0.9 * reference_keyframe_matches || inlier_num < 15)
        return false;

    if(local_mapping_idle)
        return true;
    else {
        <LocalMapping> InterruptBA(); </LocalMapping>
        if(<LocalMapping> KeyframesInQueue() < 3 </LocalMapping>)
            return true;
        else
            return false;
    }
}
```

# Local Mapping
### KeyFrame Insertion


### Recent MapPoints Culling

### New Points Creation

### Local BA

### Local KeyFrames Culling

# Loop Closing
### Optimise Essential Graph

### Loop Fusion

### Compute Sim3

### Candidates Detection
