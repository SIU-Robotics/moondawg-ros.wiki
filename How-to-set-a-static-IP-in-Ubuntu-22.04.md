# How to set a static IP in Ubuntu 22.04
## Prerequisites
- Be on Ubuntu 22.04
- Know what the subnet gateway is
- Know what the subnet mask is
- Know what IP is available for the taking
- Execute `ifconfig` to view interfaces
## Steps
1. Using `nano`, edit the file in the directory /etc/netplan/ which looks like it could be the interface. For example:
`nano /etc/netplan/00-installer-config.yaml`
2. Edit the interface corresponding with the one listed in `ifconfig` to use the following values
```
addresses:
    - {ip}/{mask (probably /24 or /25)}
nameservers:
    addresses: [1.1.1.1]
routes:
    - to: default
      via: {gateway}