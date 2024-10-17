1. Create swap file
```
sudo fallocate -l 2G /swapfile
```
2. Change permission of swap file
```
sudo chmod 600 /swapfile
```
3. Create swap space
```
sudo mkswap /swapfile
```
4. Enable swap
```
sudo swapon /swapfile
```
5. Automount at boot time
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab