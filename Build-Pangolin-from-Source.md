# 1 Get Pangolin
```console
cd ~
git clone --recursive https://github.com/stevenlovegrove/Pangolin.git
cd ~/Pangolin
```

# 2 Install dependencies (as described above, or your preferred method)
```console
cd ~/Pangolin
./scripts/install_prerequisites.sh recommended
```

# 3 Build & Install
```console
cmake -B build -GNinja
cmake --build build
cd build
sudo ninja install
```