This is an XML-C++ like Psuedo Code for the Monocular Camera version.  
For instructions on reading this Pseudo Code please refer to [Code Explanation](Code Explanation)  
## Whole Tracking Process
```cpp
<Tracking>
	Track() {
		if(only_tracking) {
			if(mVelocity.empty() || mCurrentFrame.mnId < mnLastRelocFrameId+2) {
				TrackReferenceKeyFrame();
			} else {
				TrackWithMotionModel();
			}
		}
	}
</Tracking>
```

## Detailed Implementations
### Track Reference KeyFrame
```cpp
<Tracking>
	TrackReferenceKeyFrame() {
		<ORBMatcher>
			ORBmatcher matcher(nnratio = 0.7);
			nmatches = SearchByBoW(reference_keyframe, current_keyframe, ..);
		</ORBMatcher>

		if(nmatches < 15) return false;

		discard_outliers
		return (reference_current_matches > 10);
	}
</Tracking>
```

### Track with Motion Model
```cpp
<Tracking>
	TrackWithMotionModel() {
		ORBmatcher matcher(0.9);

		UpdateLastFrame();
	}
</Tracking>
```