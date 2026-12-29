# Colorful-Gloving_Animated_effects

Open [index.html](index.html) to inspect this browser exercise.

## Check the text font before sizing the border effect

[index.html](index.html) requests Playfair from Google Fonts, while [main.css](main.css) falls back to `serif` if it is unavailable. The link is inline-block with 30px horizontal padding and 4px letter spacing, not a fixed-width button. Disable only the font request in a local test and compare the text width and resulting edge span travel; the decorative spans use percentage widths/heights and therefore follow the changed link box.
