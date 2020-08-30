Occasionally, running an Ethernet cable to the device to complete setup and install programs is impractical, or you may need networking out of the box (e.g. a headless configuration). In the [tools](https://github.com/jtmorris/RPi4-Arch-Install/tree/master/tools) subdirectory of this repository is [a script](https://github.com/jtmorris/RPi4-Arch-Install/blob/master/tools/setup-wifi.sh) that will configure a WiFi connection. It is intended to be run immediately after the creating partitions and filesystem script(s). However, it should work at any point from any Linux computer.

The script will need to mount partitions, so make sure to run it with a user with sufficient permissions (e.g. root).

The script takes 3 arguments:
1. The device file for the microSD card of the Arch install.
2. The SSID of the WiFi network you wish to connect to.
3. The password for the WiFi network you wish to connect to.

Example:
`sudo tools/setup-wifi.sh /dev/sda "My Awesome WiFi SSID" "My Awesome Password"`

