[Foxglobe](https://foxglove.dev/)
[ros2 bag to mcap](https://foxglove.dev/blog/importing-your-ros2-data-into-foxglove-data-platform)

Foxglove is a tool that allow us to visualize and analyze data, plus many other things.
It has problems connecting directly to ros2 but is possible with ros1_bridge.

For using it with ros2 bags they have to be in mcap format.
There are two ways for this.
First, transform a ros2 bag to mcap format.
Second, record bag directly in mcap format.

# Installation of mcap converter:
Download the latest release from [Releases](https://github.com/foxglove/mcap/releases)
It is an exe so you only have to run it
``` bash
./mcap convert your_input.db3 my_output.mcap
```

# Installation of mcap pluggin [Documentation](https://github.com/ros-tooling/rosbag2_storage_mcap)
``` bash
sudo apt install ros-foxy-rosbag2-storage-mcap
```
``` bash
ros2 bag record -s mcap /topic1 /topic2 ...

ros2 bag play -s mcap path/to/your_recording.mcap

ros2 bag info -s mcap path/to/your_recording.mcap
```
