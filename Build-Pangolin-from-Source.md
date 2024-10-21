```console
# Get Pangolin
cd ~
git clone --recursive https://github.com/stevenlovegrove/Pangolin.git
cd Pangolin

# Install dependencies (as described above, or your preferred method)
./scripts/install_prerequisites.sh recommended

# May need to manually execute following two lines
cmake -B build -GNinja
cmake --build build
```