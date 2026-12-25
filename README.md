# ASCII Christmas tree

![An ASCII Christmas tree with a rainbow garland, gifts and a reindeer, under the words Merry Christmas](preview.jpg)

A 3D Christmas tree made of text characters. A gold circle spreads across the ground, a ring of light climbs up and builds the tree, then come the star, garland, gifts, a reindeer and "Merry Christmas". No sound.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

Click, tap, or press Enter to replay the animation. Add `?t=12` to the address to hold the scene at 12 seconds.

## How it works

Everything is in `index.html`, drawn with WebGL 2. The scene is rendered with one pixel per character cell, then each cell is replaced by a character in that pixel's colour. The timing of each step is in `timeline()`.

Inspired by an ASCII Christmas tree reel by @lilian.chiuuu on Instagram.
