

The easiest way to get started with ScaRF-SLAM is to use offline reconstruction. This mode takes either a ROS2 bag containing images and a trajectory, or an image folder with a corresponding pose file.

### Option 1: ROS2 Bag

The data is read with the `rosbags` Python package, so a full ROS2 installation is not required for offline reconstruction from an existing bag.

The ROS2 bag must contain:

- an image topic of type `sensor_msgs/msg/CompressedImage`
- a final trajectory topic of type `nav_msgs/msg/Path`

For example, when using the ORI dataset with ground-truth poses, [ori_insta_offline.yaml](./config/scarf_slam/ori_insta_offline.yaml) specifies:

```yaml
use_slam: false
slam_image_topic: /insta/cam0/image_raw/compressed
slam_final_trajectory_topic: /insta/poses_gt
```

Download the dataset and run the system:

```bash
python3 run_mapping.py \
  --slam_folder $OUTPUT_FOLDER \
  --input_bag $DATASET_BAG \
  --config config/scarf_slam/ori_insta_offline.yaml
```

### Option 2: Image Folder and Pose File

Prepare an image folder with timestamped image files:

```text
image_<sec>_<nsec>.jpg
image_<sec>_<nsec>.png
```

Prepare poses in either CSV format `trajectory.csv`:

```text
# counter, sec, nsec, x, y, z, qx, qy, qz, qw
0, 1769886345, 745156160, 0, 0, 0, 0, 0, 0, 1
```

or TUM format `trajectory.txt`:

```text
# timestamp tx ty tz qx qy qz qw
1769886345.745156160 0 0 0 0 0 0 1
```

Run:

```bash
cd ~/git/ScaRF-SLAM
python3 run_mapping.py \
  --slam_folder $OUTPUT_FOLDER \
  --image_folder $IMAGE_FOLDER \
  --poses $TRAJECTORY_FILE \
  --config config/scarf_slam/ori_insta_offline.yaml
```

The system first synchronizes the trajectory and image timestamps, then creates a temporary ROS2 MCAP bag with `rosbags`. The temporary bag is written under a `tmp/synced_bags` directory next to the output session folder and is deleted automatically when processing finishes.

**If you encounter a CUDA out-of-memory error, please refer to [Issue #2](https://github.com/ori-drs/ScaRF-SLAM/issues/2).**

⚠️ If the images are already rectified pinhole images, update the pinhole intrinsics and resolution in the config file and remove any `fisheye_cam*` sections:

```yaml
# Example
pinhole_intrinsics: [463.99945, 463.25045, 400, 300]
pinhole_resolution: [800, 600]
```

### Quick Start Example

You can use ORI `R05` as a short starting sequence to check that the offline mapper is configured correctly.