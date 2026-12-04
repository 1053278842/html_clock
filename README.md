# html_clock

**手绘的魔法阵时钟：白线、红枪、粉面，点一下换一套皮肤。**

大一下学期写的小作品。表冠、外环、内圈、指针一共十几张 PNG，都是自己画的，叠在一起用 CSS 旋转；顶部显示当前时间。

![首屏：黑底 + 一圈白边](docs/images/cover.png)

## 这是什么

一个 1600×900 的网页：黑底，顶部一行时间，中间是手绘的魔法阵时钟。

打开是黑底，只露出一圈很淡的白边；点一下页面，黑色蒙版淡出，换成粉色皮肤并开始旋转。

## 怎么看

直接双击 `index.html` 就能看，不需要构建、不需要依赖。

想用本地服务器也行：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 两种皮肤

| 皮肤 | 触发方式 | 素材目录 |
| --- | --- | --- |
| 白线（首屏） | 打开时，蒙版下只露白边 | `Time/` |
| 粉色 | 点击页面 | `newTime/` |

![粉色皮肤](docs/images/mode2.png)

切换时有一层黑色蒙版淡出，环和指针会先对齐当前时间，再开始旋转。

## 动起来的样子

![旋转动画](docs/images/clock.gif)

## 怎么实现的

```mermaid
flowchart LR
    A["new Date()"] --> B["setHandTime()<br/>每 50ms"]
    B --> C["顶部时间文字"]
    B --> D["时针/分针/秒针角度"]
    D --> E["RotateImg()<br/>写 transform: rotate()"]
    E --> F["13 层 PNG 叠放"]
```

- 每张图都是绝对定位，`transform-origin: 50% 55.8%` 把旋转中心定在表盘圆心。
- 每个部件是一个 `ClockComponent`，只存 `current`（当前角度）和 `handAngle`（目标角度）。
- 随机/装饰模式用 `setInterval` 每 10ms 调用 `RotateImg()`，按固定步长改角度。
- 时钟模式用 `setRotateAccordingDate()` 把时分秒换算成角度（秒 6°/秒、分 6°/分、时 30°/时）。
- 切皮肤就是 `ChangeImg()` 把各层的 `src` 换成 `newTime/` 下的图。

## 目录

```
html_clock/
├── index.html      # 页面结构：13 个 img + 时间文字
├── style.css       # 黑底、绝对定位、旋转中心
├── Go.js           # 时间、旋转、皮肤切换
├── Time/           # 白线皮肤素材
└── newTime/        # 粉色皮肤素材
```

## 已知限制

- 各层按窗口宽度的百分比定位，窗口太窄或太矮会显示不全。
- 没有做移动端适配，也没有触摸手势。
- 时间不补零（`2:16:8`），原样保留。
- 只有点击切换，没有自动轮换皮肤。

## 文档

- [怎么打开](docs/getting-started.md)：本地打开、起服务器、浏览器要求
- [玩法与两种皮肤](docs/usage.md)：点击操作、皮肤差异
- [实现原理](docs/architecture.md)：图层、角度计算、切换过渡
- [相对原版的改动](docs/changes.md)：路径大小写、居中、首屏显示

## 说明

- 素材（表冠、环、指针、蒙版）都是作者手绘的 PNG。
- 没有用任何框架或第三方库，纯 HTML + CSS + 原生 JS。
- 项目里的图片较大（`newTime/` 合计约 2 MB），首次打开会有一点加载时间。