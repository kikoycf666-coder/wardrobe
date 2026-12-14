<p align="right">
  <a href="README.md"><img src="assets/language-en-active.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh.svg" alt="简体中文" height="28"></a>
</p>

# Wardrobe

An interactive lookbook: ten illustrated outfits standing in a ring you can spin, browse as a grid, or open one at a time.

**Try it:** https://kikoycf666-coder.github.io/wardrobe/

![Ring view: ten looks standing in a circle](docs/ring.png)

## Preview

**Grid view** shows all ten looks at once, with their names.

![Grid view: all ten looks in two rows](docs/grid.png)

**Single look** opens one outfit at full size.

![Single look view: Brown Cap](docs/look.png)

## How to use

- **Spin the ring:** drag or swipe, press ← →, or click a dot or any look. It also turns by itself every 5 seconds; the pause button stops it.
- **Switch views:** use *Ring* / *Grid* on the right edge.
- **Open a look:** click the front one, or press *Open this look*. ← → moves to the next one, Esc closes it.

## Make it yours

The whole page is `index.html`, with no build step. Open it in a browser to run it.

- Outfit names are in the `LOOKS` list, under `edit names here`.
- Pictures are in `img/`: `1.webp` (640 × 1320) and a half-size `1-s.webp` for each look.
