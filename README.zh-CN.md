<p align="right">
  <a href="README.md"><img src="assets/language-en.svg" alt="English" height="28"></a>
  <a href="README.zh-CN.md"><img src="assets/language-zh-active.svg" alt="简体中文" height="28"></a>
</p>

# Wardrobe

一个可以互动的穿搭图鉴：十套插画穿搭站成一圈，可以转着看、平铺看，也可以单独放大看。

**在线体验：** https://kikoycf666-coder.github.io/wardrobe/

![环形视图：十套穿搭围成一圈](docs/ring.png)

## 预览

**平铺视图**：一次看完十套穿搭和它们的名字。

![平铺视图：十套穿搭排成两行](docs/grid.png)

**单套大图**：放大看其中一套。

![单套大图：Brown Cap](docs/look.png)

## 怎么玩

- **转圈：** 拖动或滑动、按 ← →，或者点小圆点、点任意一套。每 5 秒也会自动转，点暂停键可以停。
- **切换视图：** 点右侧的 *Ring* / *Grid*。
- **看大图：** 点最前面那套，或点 *Open this look*。← → 换下一套，Esc 关闭。

## 换成自己的

整个页面就是 `index.html`，不需要构建，用浏览器打开就能运行。

- 穿搭名字在 `LOOKS` 列表里，位置在 `edit names here` 下面。
- 图片放在 `img/`，每套两张：`1.webp`（640 × 1320）和一半大小的 `1-s.webp`。
