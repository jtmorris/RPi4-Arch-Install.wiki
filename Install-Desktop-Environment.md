# Install XFCE
This page will describe installing XFCE. Most desktop environments should have similar procedures and clear instructions on the Arch Wiki. So go there. This is just to get you rolling.

## Install Display Server and Desktop Environment
Arch has package groups that make XOrg and XFCE easy-peasy. We'll just need a display driver and network manager stuff too.

```
sudo powerpill -S xf86-video-fbdev networkmanager network-manager-applet xorg xfce4 xfce4-goodies 
```

## Install Display Manager
There are many to choose from. I've had good luck with LightDM, and it just works. To install it, choose the ["greeter"](https://wiki.archlinux.org/index.php/LightDM#Greeter) you wish to install. `lightdm-gtk-greeter` is popular and should have most dependencies already installed.
```
sudo powerpill -S lightdm-gtk-greeter
```

## Enable Some Services
```
sudo systemctl enable lightdm.service
sudo systemctl enable NetworkManager
```

## Reboot
```
sudo reboot
```
The display manager should appear. XFCE should be an environment option that is pre-selected.

## Resolution Resolution
If standard ways of setting desktop resolution don't work, Raspberry Pi resolution can be forced using the `/boot/config.txt` file.

Add the following lines to `/boot/config.txt`.
```
hdmi_group=2
hdmi_mode=82
```

Then tweak the values of those two options to your setup. All parameter options can be found in the [Raspberry Pi documentation](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md). Typically, hdmi_group will be 2 if using computer monitors and 1 if using a television. Group 2, mode 82 yields 1920x1080 resolution with 60 Hz refresh rate on a computer monitor. On a television, that would change to group 1, mode 16.
