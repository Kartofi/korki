Korki is a small and simple emoji picker that has almost all emojis.

<img src="images/pic.png">

You clone the repo and run "makepkg -si" and you are done. You can bind it in your hyprland config. The command to open it is "korki".

You can append your own CSS file to the built-in styles at runtime:

```
korki --css path/to/custom.css
```

If [amber](../amber) has generated a theme, its colors (`~/.config/amber-colors/colors.css`) are loaded automatically and override the built-in fallback colors. `--css` is applied last, so it can override both.


Credits to [emojis.wiki](https://emojis.wiki/all-emojis/) for the emojis.
