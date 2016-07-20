This is an XML-C++ like Psuedo Code for the Monocular Camera version.  
For instructions on reading this Pseudo Code please refer to [Code Explanation](Code Explanation)  
## Whole Tracking Process
```cpp
<Tracking>
	Track() {
		CheckReplacedInLastFrame();

		if(!only_tracking) {
			if(state == OK) {
				if(mVelocity.empty() || mCurrentFrame.mnId < mnLastRelocFrameId+2) {
					TrackReferenceKeyFrame();
				} else {
					TrackWithMotionModel();
				}
			} else { Relocalization();}

			TrackLocalMap();
		} else {
			Now I don't care about this only_tracking mode 
			so I don't want to read this part
		}

		if(everything_good_till_now) {
			velocity = current_motion * last_motion;
			clean_and_delete_things

			if(NeedNewKeyFrame())
				CreateNewKeyFrame();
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
		ORBmatcher matcher(nnratio = 0.9);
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

### Relocalization
Relocalization is performed when tracking is lost. Query KeyFrame Database for keyframe candidates for relocalisation.  
```cpp
<Tracking>
Relocalization() {
	<KeyFrameDatabase>
		candidate_keyframes = DetectRelocalizationCandidates() {
			for(bag_of_word in current_frame.bag_of_words)
				search_for_shared_words
			compare_frames_that_share_enough_words
			compute_similarity_score
			accumulate_score_by_covisibility

			return keyframes_whost_score_>_0.75*bestScore
		}
	</KeyFrameDatabase>
	ORBmatcher matcher(nnratio = 0.75);
	<PnPsolver>
		pnp_solver.SetRansacParameters(probability = 0.99,
										minInliers = 10,
										maxIterations = 300,
										minSet = 4,
										epsilon = 0.5,
										threshold = 5.991);
	</PnPsolver>

	while(candidates_num > 0 && !match_found) {
		<PnPsolver> pnp_solver.iterate(5, ..); </PnPsolver>
		if(ransac_max)
			discard_frame

		if(camera_pose_computed) {
			good_point_num = Optimizer::PoseOptimization();

			if(good_point_num > 10) {
				update_outlier_mappoints
				if(inlier < 50) {
					<ORBMatcher> SearchByProjection(threshold = 10, ORB_distance = 100); </ORBMatcher>
					if(inlier < 50 && inlier > 30)
						SearchByProjection(threshold = 3, ORB_distance = 64)_again_and_optimize 
				}
			}
		}
	}
	update_everything
}
</Tracking>
```

### Track in Local Map
```cpp
<Tracking>
TrackLocalMap() {
	UpdateLocalMap() {
		UpdateLocalKeyFrames();
		UpdateLocalPoints();
	}
	SearchLocalPoints() {
		project_points
		check_visibility
		search_with_matcher
	}
}
</Tracking>
```

### New KeyFrame
```cpp
<Tracking>
NeedNewKeyFrame() {
	if(local_mapping_freezed)
		return false;

	if(frame_passed < threashold)
		return false;

	
}
</Tracking>
```