# Fix Error: `cv_bridge/cv_bridge.h: No such file or directory`
Replace `cv_bridge.h` with `cv_bridge.hpp`. Inspired by [this](https://github.com/ros-navigation/navigation2/issues/3455) issue.

# More Errors:
```
/usr/bin/ld: CMakeFiles/stereo-inertial.dir/src/stereo-inertial/stereo-inertial-node.cpp.o: undefined reference to symbol '_ZN2cv23initUndistortRectifyMapERKNS_11_InputArrayES2_S2_S2_NS_5Size_IiEEiRKNS_12_OutputArrayES7_'
/usr/bin/ld: /lib/aarch64-linux-gnu/libopencv_calib3d.so.406: error adding symbols: DSO missing from command line
```
## Fix:
```console
export LDFLAGS="-Wl,--copy-dt-needed-entries"
cd ~/ros_ws
rm -rf build/ install/ log/
colcon build --symlink-install
```
Refer to [post](https://zhangboyi.gitlab.io/post/2020-09-14-resolve-dso-missing-from-command-line-error/).