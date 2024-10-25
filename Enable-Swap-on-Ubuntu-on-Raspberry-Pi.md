Refer to this [guide](https://linuxize.com/post/how-to-add-swap-space-on-ubuntu-18-04/)

# 1 Remove Existing SWAP
  1. Deactivate swap space
  ```console
  sudo swapoff -v /swapfile
  ```
  2. Remove the swap file entry `/swapfile swap swap defaults 0 0` from the `/etc/fstab` file.
  3. Remove swap file
  ```console
  sudo rm /swapfile
  ```

# 2 Create New SWAP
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