My xmonad config
# Prerequisite (Void)
- `haskellstack`
- `ncurses-libtinfo-libs ncurses-libtinfo-devel libX11-devel libXft-devel libXinerama-devel libXrandr-devel libXScrnSaver-devel pkg-config`
- required files:
    - `~/.config/xmonad`
    - `~/.config/xmonad/xmonad.hs`
    - `~/.config/xmonad/xmonad`         --> `https://github.com/xmonad/xmonad`
    - `~/.config/xmonad/xmonad-contrib` --> `https://github.com/xmonad/xmonad-contrib`
- run `stack init` once if stack project hasn't been initialized

# Build
```{bash}
stack install
# xmonad executable in ~/.local/bin
```
# Configure
```{bash}
# rerun this after changing config 
xmonad --recompile
```
