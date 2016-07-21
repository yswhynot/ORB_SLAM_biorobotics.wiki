The general algorithm of ORB-SLAM is explained in this section.  
The following diagram shows the relationship between the three threads: *Tracking*, *Local Mapping*, and *Loop Closing*.  


![ORB SLAM System Overview](img/orb_slam_paper.png)
<div align="center"> System Overview (Taken from the <a href="http://webdiis.unizar.es/~raulmur/MurMontielTardosTRO15.pdf"> original paper </a>) </div><<hr>

A detailed diagram of the Tracking thread is shown here:  
<div align="center">
	<img src="img/ORB_SLAM_tracking.png" >
</div>
<div align="center"> Tracking Thread Flowchart </div>
Details could be found in the psuedo code of [Code Explanation](Code-Explanation) section.