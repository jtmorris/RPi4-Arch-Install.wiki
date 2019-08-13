# Install XFCE
This page will describe installing XFCE. Most desktop environments should have similar procedures and clear instructions on the Arch Wiki. So go there. This is just to get you rolling.

## Install Display Server and Desktop Environment
Arch has package groups that make this easy-peasy.

```
sudo powerpill -S xorg xfce4 xfce4-goodies xf86-video-fbdev networkmanager
```

## Install Display Manager
There are many to choose from. I've had good luck with LightDM, and it just works. To install it, choose the ["greeter"](https://wiki.archlinux.org/index.php/LightDM#Greeter) you wish to install. `lightdm-gtk-greeter` is popular and should have most dependencies already installed.
```
sudo powerpill -S lightdm-gtk-greeter
```

## Enable Service
```
sudo systemctl enable lightdm.service
```

## Reboot
```
sudo reboot
```
The display manager should appear. XFCE should be an environment option that is pre-selected.
