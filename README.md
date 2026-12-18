# Colorful-Gloving_Animated_effects

## Audit the edge delays as CSS time values

In [main.css](main.css), the overall hover uses `transition-delay: 1s`, but several edge rules use unitless fractions such as `0.5`, which is not a valid nonzero CSS time. Inspect the computed delays on the four spans before comparing their intended stagger.
