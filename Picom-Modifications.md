All changes are made in the file `~/.config/picom.conf` located in the user's home directory. 

- **Shadow Exclusion**
I simply disable shadows globally through setting `shadow = false;` in `picom.conf`. If you want more specific customization, here are snippets for `firefox` (_picom.conf will already contain a rule for firefox, but it is deprecated_) and `polybar`:
```
"class_g = 'Polybar'",
"class_g = 'firefox'",
``` 
The `class_g` rule uses the `WM_CLASS` property of X windows. You can find this property through a terminal command: 
```
xprop WM_CLASS
```

- **Transparency**
(Line of code under `opacity-rule = []`)
Here, XY = opacity of window out of 100.
```
"XY:class_g = 'WM_CLASS'",
"80:class_g = 'Alacritty'",
```