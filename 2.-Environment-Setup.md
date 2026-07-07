### Create Conda Environment

```bash
conda create -n scarf-slam python=3.11
conda activate scarf-slam
```

### Install Depth Anything 3

Check the [official repository](https://github.com/bytedance-seed/depth-anything-3) for more details.

```bash
cd ~/git/
git clone https://github.com/ByteDance-Seed/Depth-Anything-3.git
cd Depth-Anything-3

pip install xformers torch\>=2 torchvision
pip install -e .
```

(Optional) To include sky masks in DA3 predictions, open `da3.py`, find the `NestedDepthAnything3Net` class, then update its `forward` function by adding the following line just before the return statement:
```python
output.sky = metric_output.sky
```

### Install Other Dependencies

```bash
pip install rosbags open3d gtsam vismatch
```

- [`rosbags`](https://ternaris.gitlab.io/rosbags/): pure-Python library for reading and writing ROS bag files.
- [`open3d`](https://www.open3d.org/): library for 3D data processing and visualization.
- [`gtsam`](https://gtsam.org/): factor-graph optimization library for robotics and computer vision.
- [`vismatch`](https://pypi.org/project/vismatch/): unified API for image matching models.

### (Optional) Install OV-SLAM

OV-SLAM refers to [OpenVINS](https://docs.openvins.com/getting-started.html) plus [ov_secondary](https://github.com/ori-drs/ov_secondary_scarf.git) for pose graph optimization.

```bash
sudo apt update
sudo apt install libeigen3-dev libboost-all-dev libceres-dev

cd ~/ros2_ws/src
git clone https://github.com/rpng/open_vins.git
git clone https://github.com/ori-drs/ov_secondary_scarf.git
cd ~/ros2_ws
colcon build --symlink-install
```

Our implementation requires `Ceres 2.2.0`. For compatibility with older Ceres versions, use the [compat/ceres-2.0.0](https://github.com/ori-drs/ov_secondary_scarf/tree/compat/ceres-2.0.0) branch.
