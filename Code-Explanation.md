I have made the Psuedo code XML-C++ like for easy reference.
## XML Tags  
  The name of the XML Tags indicate which file the function/content is located.  
  For example:
```xml
<Tracking>
	GrabImageMonocular();
</Tracking>
```
  This means that the `GrabImageMonocular()` function can be found inside the `Tracking.h` and the source is inside `Tracking.cc`

## Functions
  All the functions with brackets following are **exact** function names used in the ORB_SLAM library. However, the input parameters are not specified for easier reading.  
  Functions without brackers are used to indicate the logic. No corresponding functions could be found in the ORB_SLAM library.

## Index of Psuedo Code
  [Overall Structure](Overall-Structure)	
  [Monocular Initialization](Monocular-Initialization)    
  [Monocular Tracking](Monocular-Tracking)

## Remarks
Drawing and visualization related code are ignored in the explanation.