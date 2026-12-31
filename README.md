# MAX v26.45.0 camera/mic WebView origin PoC

- Page A (bot page, origin A): https://mishakfkf-rgb.github.io/max-camera-poc/test_bot_page.html
- Page B (attacker page, origin B): https://cdn.jsdelivr.net/gh/mishakfkf-rgb/max-camera-poc@main/test_attacker_page.html

Page A requests camera/mic via MAX PermissionsManager and links to Page B.
Page B (different origin) calls getUserMedia and displays GRANTED/DENIED.
