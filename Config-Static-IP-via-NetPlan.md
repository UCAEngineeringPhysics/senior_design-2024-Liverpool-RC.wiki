Refer to this [post](https://code.mendhak.com/ubuntu-2404-set-static-ip-address-using-netplan/)

Edit `/etc/netplan/50-cloud-init.yaml` with following configs.

```yaml
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    version: 2
    wifis:
        renderer: networkd
        wlan0:
            access-points:
                BotSpot:  # ssid
                    password: 9ae58c8a57a189265660e4a672ccf0ebbc6bb3deff9a4c91d3d046e5f6a993c7
            dhcp4: false
            optional: true
            addresses:
              - 192.168.0.100/24  # ip address
            routes:
              - to: default
                via: 192.168.0.1  # gateway
            nameservers:
                addresses: [161.31.28.27, 8.8.8.8]  # dns server


```