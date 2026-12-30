# Colorful-Gloving_Animated_effects

Source: [index.html](index.html).

## Scope the neon style before adding other links

[main.css](main.css) targets bare `a` and `a:hover`, plus descendant spans by child index. As written, a navigation link added alongside the neon sample would inherit uppercase text, 30px horizontal padding and the same hover fill; its spans could also become moving edges. In a derivative, use a dedicated component class for these selectors. Check an ordinary text link and the sample side by side.
