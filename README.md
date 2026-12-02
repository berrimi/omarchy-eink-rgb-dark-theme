# E-Ink RGB (Dark): an Omarchy theme

Color e-ink (Kaleido-style) after dark: charcoal paper, washed-out inks, dithered gradients,
a faint RGB filter mosaic, and a little ghosting.

## Install

    cp -r eink-rgb-dark ~/.config/omarchy/themes/
    omarchy theme set eink-rgb-dark

## What is inside

- colors.toml: Omarchy 4 palette (mode = "dark"). Everything else is generated from it.
- preview.png: 1800x1012 theme-switcher thumbnail (a mock; replace it with a real screenshot if you like).
- backgrounds/: 6 colour stills, 2 grayscale stills (07, 08) and one live wallpaper (09, looping mp4).
- backgrounds/intros/01-halftone-sun.mp4: the theme intro. It is paired with 01-halftone-sun.webp by
  matching file name, plays at login and when this background is selected, and ends on the still.

## Notes

- Cycle wallpapers with `omarchy theme bg next`; the live loop shows up in the picker beside the stills.
- Intros can be toggled with `omarchy theme bg intro toggle`. Appearance > Animations also stops them.
- Only colour files and media are shipped, so the theme installs cleanly from a git repo too.
# omarchy-eink-rgb-dark-theme
