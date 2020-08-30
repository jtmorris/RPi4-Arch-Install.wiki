# Guide to Installing Arch Linux on Raspberry Pi 4

## Extract Arch root filesystem to a properly structured microSD card
Full guide available here: https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-4#installation

This repository contains a script that automates the procedure up to, but not including, step 10. Clone the repo to a *NIX system. `cd` into the repo directory. Enter the microSD card to write to and find it's device file. Then execute the script passing the device file as an argument. See the README for more details.

## Setup WiFi (Optional) ##
Occasionally, running an Ethernet cable to the device to complete setup and complete initial installation and configuration is impractical, or you may need networking out of the box (e.g. a headless configuration). In the [tools](https://github.com/jtmorris/RPi4-Arch-Install/tree/master/tools) subdirectory of this repository is [a script](https://github.com/jtmorris/RPi4-Arch-Install/blob/master/tools/setup-wifi.sh) that will configure a WiFi connection. It is intended to be run immediately after the creating partitions and filesystem script(s). However, it should work at any point from any Linux computer.

The script will need to mount partitions, so make sure to run it with a user with sufficient permissions (e.g. root).

The script takes 3 arguments:
1. The device file for the microSD card of the Arch install.
2. The SSID of the WiFi network you wish to connect to.
3. The password for the WiFi network you wish to connect to.

Example:
`sudo tools/setup-wifi.sh /dev/sda "My Awesome WiFi SSID" "My Awesome Password"`



## Boot and configure the Arch system
Insert the microSD card into a Raspberry Pi 4 with an ethernet cable connected. Execute step 10 of the guide linked above. Complete the [ArchWiki configuration section](https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system) of the installation guide.

* Login as root. Default user and password are both "root".
* Execute the following commands:
   ```
   pacman-key --init
   pacman-key --populate archlinuxarm
   pacman -Syyuu
   ```
* Enable bash auto-completion to make the remaining commands easier to type.
   ```
   pacman -S bash-completion
   ```
* Set timezone with the following commands, replacing *Region* and *City* with yours:
   ```
    ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
   ```
* Set localization, replacing `en_US.UTF-8 UTF-8` with your localization.
   * Uncomment `en_US.UTF-8 UTF-8` in `/etc/locale.gen`.
   * Execute the following command: `locale-gen`
* Edit the file `/etc/locale.conf` and alter the content to `LANG=en_US.UTF-8`
* Change the hostname by replacing`alarmpi` default hostname in `/etc/hostname`
* Update the static hostname lookup in `/etc/hosts` with the following, replacing `NEW-HOSTNAME` with your hostname.
   ```
   127.0.0.1	localhost
   ::1		localhost
   127.0.1.1	NEW-HOSTNAME.localdomain	NEW-HOSTNAME
   ```
* Disable those annoying "audit" messages.
   * `echo "audit=0" >> /boot/cmdline.txt`
   * `systemctl mask systemd-journald-audit.socket`
* Reboot with `reboot`.

* Login as root.
* Change the root password with `passwd`
* Change the default user's username `alarm`. Replace `NEW_USERNAME` below with the new username you wish to use.
   * `usermod -l NEW_USERNAME alarm`
   * `usermod -d /home/NEW_USERNAME -m NEW_USERNAME`
   * `groupmod -n NEW_USERNAME alarm`
* Change the new user's password.
   * `passwd NEW_USERNAME`

* Install `sudo`
   * `pacman -S sudo`
* Configure sudo to allow all users in `wheel` group to sudo by editing `/etc/sudoers` and uncommenting or adding `%wheel ALL=(ALL) ALL`
* Add the new user you just created to `wheel`. Execute following command replacing `NEW_USERNAME` with your new username.
   * `usermod -aG wheel NEW_USERNAME`
* Switch to your new user, and use that from now on. If you need root, sudo it!






Resources:
* Arch Linux for Arm basic installation guide: https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-4#installation
* Arch Linux Initial Configuration Guide: https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system

