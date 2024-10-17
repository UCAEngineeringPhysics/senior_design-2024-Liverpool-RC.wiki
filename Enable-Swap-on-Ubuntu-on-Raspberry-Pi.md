1. Create swap file
```console
sudo fallocate -l 2G /swapfile
```
2. Change permission of swap file
```console
sudo chmod 600 /swapfile
```
3. Create swap space
```console
sudo mkswap /swapfile
```
4. Enable swap
```console
sudo swapon /swapfile
```
5. Automount at boot time
```console
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab
```