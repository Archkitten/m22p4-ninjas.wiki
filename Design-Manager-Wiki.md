## NOTES FROM BIRDS OF A FEATHER:
Need to extend layout.html, not navbar\
Use given code, then build off of that: (https://github.com/nighthawkcoders/nighthawk_csp/blob/master/templates/layout.html)

{% block content %}: content is a variable; use it to override layout
* Keep bootstrap, navbar, but override colors, body, etc.

Create document to describe layout, keep in wiki and share with teammates\
* [Design Layout Padlet](https://padlet.com/cwang0207/wfrngs2c1mvj5jjq)\

**Create blueprint directory: goal** (so that not everyone will be editing the main.py, avoid merge conflict)\

2 themes in website
* Ex: greenscale and grayscale, light mode and dark mode
* Something that triggers an event and changes your mode, and persists across page changes
* Website should have multiple color themes: primary, secondary
* Use local storage to preserve theme change in website

THEME IDEA: Daytime background to nighttime background