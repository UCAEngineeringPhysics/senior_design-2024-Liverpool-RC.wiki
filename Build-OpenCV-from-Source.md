# Update and Upgrade
```console
sudo apt update && sudo apt upgrade
```

# Install compiler and build tools
```console
sudo apt install build-essential cmake ninja-build make unzip wget
```

# Download Sources
```console
cd ~
mkdir ~/OpenCV && cd ~/OpenCV
git clone https://github.com/opencv/opencv.git
git -C opencv checkout 4.x
git clone https://github.com/opencv/opencv_contrib.git
git -C opencv_contrib checkout 4.x
```

# Configure and Build
- Configure - generate build scripts for the preferred build system:
```console
mkdir -p build && cd build
cmake -GNinja -DOPENCV_EXTRA_MODULES_PATH=../opencv_contrib/modules ../opencv
```
- Build - run actual compilation process:
```console
ninja
```

