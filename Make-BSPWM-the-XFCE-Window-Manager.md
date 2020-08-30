# BSPWM as XFCE Window Manager
If so desired, you can combine the twin powers of XFCE and BSPWM by using BSPWM as the window manager. It could soften the transition or provide a comfy fallback for other users.

## Disable XFCE Saved Sessions
```
xfconf-query -c xfce4-session -p /general/SaveOnExit -s false
```
Then navigate to _Applications > Settings > Session and Startup > Sessions_ and press the _Clear saved sessions button_ to remove all previously saved sessions.

## Install BSPWM and SXHKD
```
sudo powerpill -S bspwm sxhkd
```

Configuration files are loaded from `~/.config/bspwm/bspwmrc` and `~/.config/sxhkd/sxhkdrc`. Copy in some configuration files. Sample files in the [configs](https://github.com/jtmorris/RPi4-Arch-Install/tree/master/configs) directory of this repository.

## Set BSPWM As Window Manager
```
xfconf-query -c xfce4-session -p /sessions/Failsafe/Client0_Command -t string -sa xfsettingsd
xfconf-query -c xfce4-session -p /sessions/Failsafe/Client1_Command -t string -sa bspwm
```
