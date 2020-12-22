```
sudo pacman -S zsh
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```
You will need to log out and relogin (or just reboot) before terminals open using zshell instead of bash. However, in the meantime, just type `zsh` in a bash prompt to fire up zshell.
```
cd ~/.oh-my-zsh/custom/themes/
curl -O https://raw.githubusercontent.com/caiogondim/bullet-train-oh-my-zsh-theme/master/bullet-train.zsh-theme
```
Edit `~/.zshrc` and change line to `ZSH_THEME="bullet-train"`.


***

If glyphs and symbols are not showing properly, make sure the LC_CTYPE is UTF-8 by running the following command as your user.
```
export LC_CTYPE="en_US.UTF-8"
```