# FAST-LIO2 Modified Replacement Files

This repository contains a set of modified files based on the original [hku-mars/FAST_LIO](https://github.com/hku-mars/FAST_LIO) project. It is not a complete ROS package. To use these modifications, first download, configure, and build the original FAST-LIO project following the official instructions, then replace the corresponding files in the original FAST-LIO project with the files provided in this repository.

Except for the file replacement steps described in this README, dependency installation, compilation, launch commands, parameter settings, and rosbag examples are the same as the original FAST-LIO workflow. Please refer to the original documentation here: [FAST_LIO README.md](https://github.com/hku-mars/FAST_LIO/blob/main/README.md).

## File Replacement

Copy the files in this repository to the corresponding paths in the original FAST-LIO project and overwrite the existing files:

| File in this repository | Target path in the original FAST-LIO project |
| --- | --- |
| `esekfom.hpp` | `include/IKFoM_toolkit/esekfom/esekfom.hpp` |
| `use-ikfom.hpp` | `include/use-ikfom.hpp` |
| `laserMapping.cpp` | `src/laserMapping.cpp` |
| `velodyne.yaml` | `config/velodyne.yaml` |

It is recommended to back up the original files before overwriting them, so that you can restore them or compare differences if needed.

## Usage

### 1. Get the original FAST-LIO project

Clone the original FAST-LIO project and initialize its submodules according to the official instructions:

```bash
cd ~/catkin_ws/src
git clone https://github.com/hku-mars/FAST_LIO.git
cd FAST_LIO
git submodule update --init
```

### 2. Replace the modified files

Assume this repository is located at `/path/to/modified_fast_lio_files`, and the original FAST-LIO project is located at `~/catkin_ws/src/FAST_LIO`. You can replace the files as follows:

```bash
cd ~/catkin_ws/src/FAST_LIO

cp /path/to/modified_fast_lio_files/esekfom.hpp include/IKFoM_toolkit/esekfom/esekfom.hpp
cp /path/to/modified_fast_lio_files/use-ikfom.hpp include/use-ikfom.hpp
cp /path/to/modified_fast_lio_files/laserMapping.cpp src/laserMapping.cpp
cp /path/to/modified_fast_lio_files/velodyne.yaml config/velodyne.yaml
```

If you copy the files manually through a graphical file manager, please make sure the target paths match the table above.

### 3. Build

After replacing the files, return to the root of your catkin workspace and rebuild:

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

If the original FAST-LIO project has already been built before the replacement, it is recommended to run `catkin_make` again to ensure the modified code is compiled.

### 4. Run

The running procedure is the same as the original FAST-LIO project. For example, for a Velodyne configuration, you can run:

```bash
roslaunch fast_lio mapping_velodyne.launch
```

Then start the corresponding LiDAR driver or play a rosbag. For other LiDAR types, IMU extrinsics, topic names, time synchronization, PCD saving, and other configuration options, please continue to follow the original FAST-LIO README.

## Odometry Output Path

The modified `laserMapping.cpp` writes the estimated odometry results to a text file. The current output path is set as:

```cpp
odom_file.open("/home/yin/odometry.txt");
```

This path is only the default path used in the local experimental environment. Before running the program on another machine, users should revise this path in `laserMapping.cpp` according to their own system username and directory structure, and make sure the target directory exists and has write permission. For example:

```cpp
odom_file.open("/home/your_username/odometry.txt");
```

## Notes

- This repository only provides the modified replacement files. It does not include the complete original project files such as `CMakeLists.txt`, `package.xml`, `launch/`, `msg/`, or `include/ikd-Tree/`.
- Please make sure the original FAST-LIO project can be compiled successfully in your environment before replacing the files.
- Parameters in `velodyne.yaml`, such as `lid_topic`, `imu_topic`, `scan_line`, `timestamp_unit`, `extrinsic_T`, and `extrinsic_R`, still need to be adjusted according to your actual sensor setup.
- Dependency installation and running procedures for different LiDAR types, such as Livox, Ouster, and Velodyne, should still follow the original FAST-LIO documentation.

## Acknowledgements

This work is modified based on the open-source FAST-LIO / FAST-LIO2 project from hku-mars. We thank the original authors for releasing this efficient and robust LiDAR-Inertial Odometry system.

Original project:

- https://github.com/hku-mars/FAST_LIO

If this modified code is used in papers, projects, or further development, please also cite and follow the relevant instructions and license requirements of the original FAST-LIO project.

FAST-LIO2 citation:

```bibtex
@ARTICLE{9697912,
  author={Xu, Wei and Cai, Yixi and He, Dongjiao and Lin, Jiarong and Zhang, Fu},
  journal={IEEE Transactions on Robotics},
  title={FAST-LIO2: Fast Direct LiDAR-Inertial Odometry},
  year={2022},
  volume={38},
  number={4},
  pages={2053-2073},
  keywords={Laser radar;Robots;Real-time systems;Feature extraction;Data structures;Point cloud compression;Kalman filters;Aerial systems;sensor fusion;simultaneous localization and mapping (SLAM)},
  doi={10.1109/TRO.2022.3141876}
}
```
