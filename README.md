# Colorful-Gloving_Animated_effects

Open [index.html](index.html) to inspect the browser exercise.

## Separate glow intensity from glow radius

The settled hover shadow in [main.css](main.css) lists two identical `0 0 10px #2196f3` layers, followed by 40px and 80px layers. Repeated shadows contribute to the brightness of the composite glow; deduplicating the first two declarations is therefore a visual change, not merely formatting. Temporarily disable one 10px layer while keeping the larger layers unchanged and compare the center and outer halo after the hover delay.
