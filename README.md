# Lane Runner Arcade

A fun, nostalgic **2D arcade game** inspired by the legendary *Frogger*, built from scratch using **Python + OpenGL (freeglut)** with pure immediate-mode rendering and the classic **mid-point line & circle algorithms**.

### Gameplay
- Choose your character at the start: **Cat** (slower, 3 lives) or **Mouse** (faster, 3 lives)
- Goal: Cross the deadly multi-lane highway and reach the top safely!
- Avoid fast-moving **cars**, **buses**, and in Level 3 – mysterious **black holes** that teleport you!
- Collect **yellow coins** (+10 points) and rare **hearts** (+1 life)
- Grab **orange upward arrows** to speed up your character
- Grab **pink downward arrows** to slow down all traffic (very useful!)
- Reach the top lane multiple times to advance through **3 increasingly difficult levels**

### Features
- Fully functional **3-level progression** with increasing speed and obstacles
- **Lives system** with beautiful heart UI (one heart turns gray before being lost)
- **Score system** – coins, crossing bonus, and level completion
- **Pause / Resume** and **Restart** buttons
- **Character selection screen** with mouse click interaction
- **Black hole portals** in Level 3 (teleport from bottom to top or vice versa)
- **Dynamic traffic** – cars and buses that wrap around the screen
- **Coin spawning system** with collision collection
- Smooth keyboard controls (WASD) and responsive mouse menu

### Controls
- **WASD** – Move your character
- **Mouse Click** – Select character, Start, Pause, Restart, Quit

### Tech Highlights
- Hand-coded **midpoint circle** and **8-zone line drawing algorithm**
- Axis-Aligned Bounding Box (AABB) collision detection
- No external libraries except `PyOpenGL` and `freeglut`
- Pure immediate-mode OpenGL (classic `glBegin/glEnd` style – educational & retro!)

# Can you beat all 3 levels?
