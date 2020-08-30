# Speed Up Package & AUR package maintenance
Chances are, you will be installing a lot of packages on your new Arch install. The default package manager downloads packages sequentially, which wastes a lot of time when full bandwidth isn't being used, and wastes time dealing with the stuff between downloads. Odds are you also want AUR support, and rather than manually building each package, an AUR helper is nice.

To do this, we're going to install a `pacman` wrapper, called `powerpill`, and either `yay` or `trizen` as an AUR helper. I've used both. Both are decent and basic operations are done the same way. `powerpill` is available as an AUR package, so let's start with the AUR helper, then use it to install `powerpill`

## AUR Helper
These instructions will showcase installing `yay`, and the remainder of this guide will use that. If you prefer `trizen`, or a different AUR helper, installation will be effectively identical, just change the names.

**Install a few dependencies:**
   ```
   sudo pacman -S base-devel git
   ```

**Install yay:**
   ```
   git clone https://aur.archlinux.org/yay.git
   cd yay
   makepkg -si
   cd ..
   rm -rf yay/
   ```
Reboot because somewhere in this process, the network often goes down.
   ```
   sudo reboot
   ```

## Install powerpill
   ```
   yay -S powerpill
   ```

In the event of a GPG key error, specify a new keyserver, then try again. Execute the below commands as your user, not as root.
```
cp /etc/pacman.d/gnupg/gpg.conf ~/.gnupg/gpg.conf
echo "keyserver keyserver.ubuntu.com" > ~/.gnupg/gpg.conf
```