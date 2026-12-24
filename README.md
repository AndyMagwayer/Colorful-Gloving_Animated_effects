# Colorful-Gloving_Animated_effects

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Test the link when hover is interrupted

The four edge transitions in [main.css](main.css) are declared only under `a:hover span:nth-child(...)`; the non-hover span rules define positions but no transition. Move the pointer away halfway through the effect and inspect the edge positions. They can snap back rather than reverse smoothly; the separate `a` transition handles the link color/background but does not apply to its child spans. Define transitions in the resting span state if a future version needs smooth exit motion.
