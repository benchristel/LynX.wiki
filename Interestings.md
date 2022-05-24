## Keyboard

It seems that `xkeysnail` processes keyboard input before `xev` sees it. E.g. pressing super+C with xkeysnail running produces the following sequence in `xev`:

```
(keysym 0xffeb, Super_L)
(keysym 0xffe4, Control_R)
(keysym 0x63, c)
(keysym 0xffeb, Super_L)
```

## Graphics
Window shadows are configurable in `ccsm` (the CompizConfig settings manager). So are animations. There are a lot of options.

## Applications

Nautilus is installed as well as Nemo! It looks nice, but doesn't have spacebar-preview.