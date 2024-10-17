# 1 Get ORB-SLAM3 with fixed stereo camera
```console
cd ~
git clone https://github.com/zang09/ORB-SLAM3-STEREO-FIXED.git
cd ORB-SLAM3-STEREO-FIXED
```

# 2 Build customized DBoW2
```console
# get opencv4.6
sudo apt install libopencv-dev 
export OpenCV_DIR=/usr/share/opencv4/

# Get Boost Serialization
sudo apt install libboost-serialization-dev

# Build
cd ~/ORB-SLAM3-STEREO-FIXED/Thirdparty/DBoW2/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j2
```

# 3 Build customized g2o
```console
cd ~/ORB-SLAM3-STEREO-FIXED/Thirdparty/g2o/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release - GNinja
ninja
```
