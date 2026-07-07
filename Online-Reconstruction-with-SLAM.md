For reproducibility and easier integration with other classical SLAM systems, ScaRF-SLAM keeps dense mapping separate from the SLAM frontend. The online reconstruction workflow is:

1. Run a classical SLAM system, such as OV-SLAM, and save the published image, odometry, and trajectory topics as a ROS2 bag. This bag captures the information that an online SLAM system would provide during runtime.
2. Run the ScaRF-SLAM mapping module on the saved ROS2 bag. The mapper reads the bag incrementally and uses only the poses available at each timestamp, which mimics the behavior of a SLAM frontend running concurrently with dense mapping.

The SLAM bag must contain:

- an image topic of type `sensor_msgs/msg/CompressedImage`, containing one image per frame
- an odometry topic of type `nav_msgs/msg/Odometry`, containing frame poses from accumulated relative motion; this stream is not affected by loop closure and corresponds to the OpenVINS output in OV-SLAM
- a trajectory topic of type `nav_msgs/msg/Path`, where each message stores the current SLAM trajectory snapshot when a new frame is added
- a final trajectory topic of type `nav_msgs/msg/Path`, containing the final trajectory produced by the SLAM system

Odometry is used for mapping keyframe selection. After selecting keyframes, ScaRF-SLAM reads the selected images and the trajectory snapshot available at the current timestamp to get current pose of selected keyframes. It does not use future trajectory data during online-style reconstruction.

Config example:

```yaml
use_slam: true
slam_trajectory_topic: /ov_slam/trajectory
slam_final_trajectory_topic: /ov_slam/trajectory_final
slam_odometry_topic: /ov_slam/odometry
slam_image_topic: /ov_slam/image/compressed
```

### Run OV-SLAM

In terminal 1:

```bash
source ~/ros2_ws/install/setup.zsh
cd ~/git/ScaRF-SLAM
ros2 launch launch/run_ov_slam.launch.py \
  output_path:=$OUTPUT_FOLDER
```

💾 The SLAM bag will automatically be saved to `$OUTPUT_FOLDER/ov_slam/ov_slam_bag` after a few seconds of inactivity once no new data is received.

In terminal 2:

```bash
source ~/ros2_ws/install/setup.zsh
ros2 bag play $DATASET_BAG --clock --rate 0.25
```

For reproducibility and stability, use slow playback rate of `0.25`. You can increase it up to `1.0` if the CPU can keep up.

### Run Online Mapping

```bash
python3 run_mapping.py \
  --slam_folder $OUTPUT_FOLDER \
  --input_bag $SLAM_BAG \
  --config config/scarf_slam/ori_insta_slam.yaml
```

### Visualization

For online visualization, enable `publish_ros2*` in the config and run:

```bash
source ~/ros2_ws/install/setup.zsh
rviz2 -d launch/scarf_slam.rviz
```

This can be slow because it publishes and subscribes to large point cloud messages. By default, the point cloud is downsampled by `0.05` for ROS2 publishing.

For visualization of the final reconstruction:

```bash
python3 scripts/vis_utils/visualize_pcd.py \
  --pcd $OUTPUT_FOLDER/recon/<trajectory>/pts_global_<suffix>.pcd \
  --downsample 0.25
```

### Quick Start Example

You can use ORI `R05` as a short starting sequence for testing the OV-SLAM loop-closure and dense mapping pipeline.