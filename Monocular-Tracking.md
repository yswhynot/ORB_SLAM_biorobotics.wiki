This is an XML-C++ like Psuedo Code for the Monocular Camera version.  
For instructions on reading this Pseudo Code please refer to [Code Explanation](Code Explanation)  
## Whole Tracking Process
```cpp
<System>
System() {
	initialize_everything
	run_3_threads
	<LoopClosing>
		LoopClosing::Run() {
			while(1) {
				if(CheckNewKeyFrames() && DetectLoop() && ComputeSim3())
					CorrectLoop();

				usleep(5000);
			}
		}
	</LoopClosing>

	<LoopMapping>
		LoopMapping::Run() {
			ProcessNewKeyFrame();
			CreateNewMapPoints();
			if(!CheckNewKeyFrames()) {
				SearchInNeighbors();
			}
			if(!CheckNewKeyFrames() && !stopRequested() && KeyFramesInMap() > 2)
				<Optimizer> LocalBundleAdjustment(); </Optimizer>

			usleep(3000);
		}
	</LoopMapping>
}


TrackMonocular() {
	<Tracking>
	GrabImageMonocular() {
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

				if(NeedNewKeyFrame()) {
					CreateNewKeyFrame() {
						set_reference_frame_to_this
						insert_new_keyframe
						update_everything
					}
				}
				discard_outliers

				if(state_lost && <Map> KeyFramesInMap() <=5 </Map>)
					<System> Reset(); </System>

				update_keyframes
			}
			update_and_insert_everything
		}
	}
	</Tracking>
}
</System>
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

</Tracking>
```

### Check Loop Closing
```cpp
<LoopClosing>
DetectLoop() {
	if(keyframe_num < 10 || passed_keyframes_since_last_loop_closing < 10)
		return false;

	compute_with_bag_of_words
	<KeyFrameDatabase> candidate_keyframes = DetectLoopCandidates(); </KeyFrameDatabase>
	if(candidate_keyframes.empty)
		return false;

	for(candidate_keyframe_group in candidate_keyframe_groups) {
		if(candidate_keyframe_group == consistant_group in consistant_groups)
			if(consistent_group_not_marked) {
				insert_consistent_group
				avoid_same_group_>_1
			}
			if(consistency > threshold) {
				insert_keyframe
				avoid_same_candidate_>_1
			}
	}
	if(no_consistent_group_found) {
		insert_new_group
	}
	update_everything
}
</LoopClosing>
```

### Correct and Fuse Loop
```cpp
<LoopClosing>
CorrectLoop() {
	stop_global_bundle_adjustment_if_there_is
	<KeyFrame> connected_keyframes = GetVectorCovisibleKeyFrames(); </KeyFrame>
	corrected_keyframe_poses = g2o::Sim3_corrected_keyframes

	for(corrected_keyframe_pose in corrected_keyframe_poses) {
		g2o::Sim3_correct_pose
		project_with_uncorrected_pose
		project_with_corrected_pose
		<MapPoint> UpdateNormalAndDepth(); </MapPoint>
		update_keyframe_poses
	}

	update_mappoints
	SearchAndFuse() {
		project_neighbor_mappoints_to_current
		remove_duplicates
	}
	update_connections_and_covisibility_graph
	<Optimizer> OptimizeEssentialGraph(); </Optimizer>
	RunGlobalBundleAdjustment();
}
</LoopClosing>
```