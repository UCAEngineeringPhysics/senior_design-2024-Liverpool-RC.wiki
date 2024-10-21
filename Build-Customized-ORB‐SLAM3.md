# 1 Get ORB-SLAM3 with fixed stereo camera
```console
cd ~
git clone https://github.com/zang09/ORB-SLAM3-STEREO-FIXED.git
cd ORB-SLAM3-STEREO-FIXED
```

# 2 Build customized DBoW2
```console
# get opencv4.6, cv_bridge may take care of this
# sudo apt install libopencv-dev 
# export OpenCV_DIR=/usr/share/opencv4/ 

# Get Boost Serialization
sudo apt install libboost-serialization-dev

# Build
cd ~/ORB-SLAM3-STEREO-FIXED/Thirdparty/DBoW2/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -GNinja
ninja
```

# 3 Build customized g2o
```console
cd ~/ORB-SLAM3-STEREO-FIXED/Thirdparty/g2o/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -GNinja
ninja
```

# 4 Build Sophus
## 4.1 Downgrade `gcc` and `g++` to 11.4
```console
sudo apt install gcc-11 g++-11
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 1
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 1
# check downgrade taking effect by
gcc -v
g++ -v
```
Refer to the [solution](https://askubuntu.com/questions/1229774/how-to-use-an-older-version-of-gcc).

## 4.2 Build
```console
cd ~/ORB-SLAM3-STEREO-FIXED/Thirdparty/Sophus/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -GNinja
ninja
sudo ninja install
```
If not build with `gcc-11`, you may get error as follows
```console
inlined from ‘Sophus::Sim2Base<Derived>::Tangent Sophus::Sim2Base<Derived>::log() const [with Derived = Sophus::Sim2<float>]’ at /home/pbd0/ORB-SLAM3-STEREO-FIXED/Thirdparty/Sophus/sophus/sim2.hpp:158:23:
/usr/lib/gcc/aarch64-linux-gnu/13/include/arm_neon.h:12531:36: error: array subscript ‘__Float32x4_t[0]’ is partly outside array bounds of ‘Eigen::internal::plain_matrix_type<Eigen::Product<Eigen::Matrix<float, 2, 2>, Eigen::Matrix<float, 2, 1>, 0>, Eigen::Dense>::type [1]’ {aka ‘Eigen::Matrix<float, 2, 1> [1]’} [-Werror=array-bounds=]
```
This [post](https://stackoverflow.com/questions/72871100/compiler-library-or-user-error-eigenarray-gcc-12-1-array-subscript) talks about using GCC 11

# 5 Extract Volcabulary
```console
cd ~/ORB-SLAM3-STEREO-FIXED/Vocabulary/
tar -xf ORBvoc.txt.tar.gz
```

# 6 [Build ORB-SLAM3-STEREO-FIXED](https://github.com/zang09/ORB-SLAM3-STEREO-FIXED)
## 6.1 Upgrade `gcc` and `g++` to 14.2
```console
sudo apt install gcc-14 g++-14
sudo ln -sf /usr/bin/gcc-14 /usr/bin/gcc
sudo ln -sf /usr/bin/g++-14 /usr/bin/g++
# check upgrade taking effect by
gcc -v
g++ -v
```
Refer to the [solution](https://askubuntu.com/questions/1229774/how-to-use-an-older-version-of-gcc).

## 6.2 Install [OpenSSL](https://github.com/openssl/openssl)
```console
sudo apt install libssl-dev
```

## 6.3 Build
```console
cd ~/ORB-SLAM3-STEREO-FIXED/
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j2  # using 4 cores may lead to an error
```