Regarding to the stucture diagram shown below:
![ORB SLAM System Overview](img/orb_slam_paper.png)
<div align="center"> System Overview (Taken from the <a href="http://webdiis.unizar.es/~raulmur/MurMontielTardosTRO15.pdf"> original paper </a>) </div>

# Tracking
### Extract ORB

### Intial Pose Estimation from last frame or Relocalisation

### Track Local Map

### New KeyFrame Decision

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
