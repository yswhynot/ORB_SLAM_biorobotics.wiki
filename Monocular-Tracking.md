This is an XML-C++ like Psuedo Code for the Monocular Camera version.  
For instructions on reading this Pseudo Code please refer to [Code Explanation](Code Explanation)  
## Whole Tracking Process
```cpp
<Tracking>
	Track() {
		CheckReplacedInLastFrame();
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

		<Frame> current_frame.SetPose(last_frame) </Frame>
		Optimizer::PoseOptimization(current_frame);

		discard_outliers
		return (reference_current_matches >= 10);
	}
</Tracking>
```

### Track with Motion Model
```cpp
<Tracking>
	TrackWithMotionModel() {
		ORBmatcher matcher(0.9);
		UpdateLastFrame() { if(MONO) return;}

		<Frame> current_frame.SetPose(velocity * last_frame.pose); </Frame>
		<ORBMatcher>
			nmatches = SearchByProjection(threshold = 15);
			if(nmatches < 20)
				nmatches = SearchByProjection(2 * threshold = 2 * 15);
			if(nmatches < 20)
				return;
		</ORBMatcher>
		
		Optimizer::PoseOptimization(current_frame);

		discard_outliers
		return (reference_current_matches >= 10);
	}
</Tracking>
```