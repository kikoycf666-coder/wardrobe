# Wardrobe

An interactive lookbook: ten illustrated outfits standing in a ring you can spin, browse as a grid, or open one at a time.

**Try it:** https://kikoycf666-coder.github.io/wardrobe/

![Ring view: ten looks standing in a circle](docs/ring.png)

[中文说明在下面](#中文说明)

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

---

## 中文说明

**Wardrobe** 是一个可以互动的穿搭图鉴：十套插画穿搭站成一圈，可以转着看、平铺看，也可以单独放大看。

**网址**：https://kikoycf666-coder.github.io/wardrobe/

**图片预览**（见上面的截图）

1. **Ring 环形**：十套穿搭围成一圈，最前面的是当前这一套
2. **Grid 平铺**：一次看完十套和它们的名字
3. **单套大图**：放大看其中一套

**怎么玩**

- 转圈：拖动或滑动、按 ← →，或者点下面的小圆点、点任意一套；每 5 秒也会自动转，点暂停键可以停
- 切换视图：点右侧的 *Ring* / *Grid*
- 看大图：点最前面那套，或点 *Open this look*；← → 换下一套，Esc 关闭

**换成自己的**：名字在 `index.html` 的 `LOOKS` 里改，图片放在 `img/`，每套两张：`1.webp`（640 × 1320）和一半大小的 `1-s.webp`。
