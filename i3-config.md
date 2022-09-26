This contains snippets of code for my `~/.i3/config` file.

# Night light
Install `redshift` which is available in most distro's package managers.
Copy/paste this:
```
# Redshift autostart
exec --no-startup-id "$kill_redshift redshift -P -O 5000"
```
You can change the temperature `5000` to something warmer (increase the number)  or something less yellow (decrease the number).

# Volume controls
Are the volume up/down/mute buttons not working?

Install the `pulseaudio-alsa` package.

# Media (music) controls
_[click here, advanced users!](https://faq.i3wm.org/question/3747/enabling-multimedia-keys.1.html)_

> `xmodmap` displays separate keys for play and pause, so we'll use `playerctl`'s `play-pause` command to toggle.

Install the `playerctl` package.
Write:
```
# Media player controls
bindsym XF86AudioPlay exec playerctl play-pause
bindsym XF86AudioPause exec playerctl play-pause
bindsym XF86AudioNext exec playerctl next
bindsym XF86AudioPrev exec playerctl previous
```

# Rofi (replacing dmenu)
Install `rofi`
```
# rofi
bindsym $mod+d exec rofi -show drun
```