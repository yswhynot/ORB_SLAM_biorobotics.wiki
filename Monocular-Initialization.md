This is an XML-C++ like Psuedo Code for the Monocular Camera version.  
For instructions on reading this Pseudo Code please refer to [Code Explanation](Code Explanation)  
## Whole Initialization Process

```cpp
<System>
	System() {

		mpVocabulary = new ORBVocabulary();

		mpKeyFrameDatabase = new KeyFrameDatabase(mpVocabulary);
		mpMap = new Map();

		tracker_thread
		mapper_thread.run
		viewer_thread.run
	}

	TrackMonocular() {
		<Tracking>
			GrabImageMonocular() {
				if(!initialized) {
					<ORBExtractor> mpIniORBextractor = new ORBextractor(); </ORBExtractor>
				}
				Track();
			}

			Track() {
				if(!initialized) {
					MonocularInitialization();
				} else {
					
				}
			}

			MonocularInitialization() {
				mCurrentFrame = Frame(.., mpIniORBextractor, ..);
				<Frame>
				Frame() {
					ExtractORB();
					UndistortKeyPoints();
					if(initial)
						ComputeImageBounds();
					AssignFeaturesToGrid() {
						FRAME_GRID_ROWS = 48
						FRAME_GRID_COLS = 64
					}
				}
				</Frame>
				<ORBMatcher> ORBmatcher matcher(nnratio = 0.9, checkOrientation = true); </ORBMatcher>

				if(matcher_num < 100)
					return

				Initializer();
				CreateInitialMapMonocular() {
					<KeyFrame> keyframe.ComputeBoW() </KeyFrame>
					for(match in matches) {
						<MapPoint>
							MapPoint();
							add_everything 
							ComputeDistinctiveDescriptors();
						</MapPoint>
					}
					<KeyFrame> keyframe.UpdateConnections() </KeyFrame>
					<Optimizer> GlobalBundleAdjustemnt(iteration = 20); </Optimizer>
					<KeyFrame> medianDepth = ComputeSceneMedianDepth(); </KeyFrame>
					if(medianDepth < 0 || TrackedMapPoint() < 100)
						return

					keyframes.SetPose();
					<MapPoint>
						SetWorldPos();
						SetReferenceMapPoints(local_map_points);
					</MapPoint>
					update_keyframes_mappoints_and_everything
				}
			}
		</Tracking>
	}
</System>
```

## Detailed Implementations
### ORB Extraction
```cpp
<ORBExtractor>
	ORBextractor() {
		resize_everything
		factor = 1.0f / scaleFactor;
		nDesiredFeaturesPerScale = nfeatures*(1 - factor)/(1 - pow(factor, nlevels));
		do_ORB_settings
	}
</ORBExtractor>
```

### ORB Matcher
```cpp
<ORBMatcher>
	SearchForInitialization() {
		TH_LOW = 50;
		HISTO_LENGTH = 30;
		<Frame>
			frame.GetFeaturesInArea() {
				knn_top_2
				match_orientation
			}
		</Frame>
	}
</ORBMatcher>
```

### Initializer
```cpp
<Initializer>
	Initialize() {
		score_h = FindHomography();
		score_f = FindFundamental();
		score_r = score_h/(score_h + score_f);
		if(score_r > 0.4)
			return ReconstructH();
		else 
			return ReconstructF();
	}
</Initializer>
```

### Create and Update MapPoint
```cpp
<MapPoint>
	MapPoint() {
		normalize_with_cam_intrinsics
	}
</MapPoint>
```

### Update Connection of KeyFrames
```cpp
<KeyFrame>
	UpdateConnections() {
		for(map_point in map_points) {
			obs = map_point.GetObservations();
			if(obs.see_this_mappoint)
				count ++;
		}

		for(count in counts) {
			if(count > threshold = 15)
				AddConnection();
		}
		if(counts.is_empty)
			max_count.AddConnection();

		sort_to_create_spanning_tree
		for(connection_pair in connection_pairs)
			AddChild();
	}
</KeyFrame>
```

### Bundle Adjustment Optimizer
```cpp
<Optimizer>
	GlobalBundleAdjustemnt() {
		BundleAdjustment();
	}

	BundleAdjustment() {
		g2o::SparseOptimizer optimizer;
		g2o::OptimizationAlgorithmLevenberg();
		set_verteces
		set_edges
		optimizer.optimize();
		convert_all_data
	}
</Optimizer>
```