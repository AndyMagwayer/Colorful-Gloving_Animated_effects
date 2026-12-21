# Colorful-Gloving_Animated_effects

## Keep the moving edges inside the link

The link in [main.css](main.css) is relatively positioned with `overflow: hidden`, while its edge spans are positioned absolutely. Reuse the overflow rule on the positioned link when moving the component; otherwise edge gradients can be visible outside the control before they slide in.
