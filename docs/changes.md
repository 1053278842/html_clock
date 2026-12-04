# 相对原版的改动

原仓库只有 `index.html`、`style.css`、`Go.js` 和两个素材目录，README 两行，没有文档和截图。

## 修的问题

| 问题 | 处理 |
| --- | --- |
| `index.html` 引用 `time/内圈.png`，目录是 `Time/` | 改成 `Time/内圈.png`，Linux/macOS 下不再裂图 |
| `Go.js` 里写 `newTIme/...`，目录是 `newTime/` | 统一成 `newTime/` |
| 图片用 `left: 700px` 固定定位，窄窗口会被挤到右边 | 改成 `left: 35%`，配合 `width: 30%` 让时钟居中 |
| 首屏被 `mb.png` 全黑蒙版盖住，要等点击才显示 | `window.onload` 里把蒙版透明度设为 0，打开就能看到时钟 |
| `filter: url(#change)` 引用的 SVG 被注释掉了 | 注释掉这条 filter，避免浏览器把图层过滤成黑块 |
| 页面高度溢出出现滚动条 | `body` 加 `overflow: hidden` |

## 新增

| 文件 | 说明 |
| --- | --- |
| `docs/getting-started.md` | 打开方式、本地服务器 |
| `docs/usage.md` | 两种皮肤、时间显示 |
| `docs/architecture.md` | 图层、角度模型、切换流程 |
| `docs/images/cover.png` | 白线皮肤截图（1600×900） |
| `docs/images/mode2.png` | 粉色皮肤截图 |
| `docs/images/clock.gif` | 粉色皮肤旋转动画（30 帧） |

## 没有改的部分

- 页面结构、图层顺序、素材全部保留。
- `Go.js` 的旋转/时间逻辑没有重写，只改了路径和首屏显示。
- 时间仍然不补零（`2:16:8`），保持原样。