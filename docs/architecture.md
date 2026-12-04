# 实现原理

## 页面结构

`index.html` 里是一个 `.imgFather` 容器，按从下到上的顺序放了 13 个 `<img>`：

| 层次 | id / 文件 | 作用 |
| --- | --- | --- |
| 1 | `b_out1`、`b_out2` | 最外层装饰环 |
| 2 | `out1` | 固定外圈 |
| 3 | `out_head` | 表冠 |
| 4 | `out2`、`out3`、`out4` | 中层环 |
| 5 | `in` | 内圈 |
| 6 | `gun`、`gun2`、`gun3`、`gun4` | 分、时、秒、毫秒指针 |
| 7 | `mb` | 切换皮肤时的黑色蒙版 |

所有图片都是绝对定位，`transform-origin: 50% 55.8%` 把旋转中心压在表盘圆心上。

## 角度模型

每个部件是一个 `ClockComponent`：

```js
function ClockComponent(idName) {
    this.obj = document.getElementById(idName);
    this.current = 0;      // 当前角度
    this.handAngle = 0;    // 时钟模式下的目标角度
    this.t = 0;            // lerp 计数
}
```

两种驱动方式：

- **装饰旋转**：`RotateImg(component, size, isRight)` 每次给 `current` 加减 `size/100` 度，然后写回 `style.transform`。
- **时钟对齐**：`setRotateAccordingDate(target, value, isH)` 把时/分/秒换算成角度，直接写 `transform`。

## 时间

```js
function setHandTime() {
    time = new Date();
    h = time.getHours(); m = time.getMinutes(); s = time.getSeconds();
    if (h > 12) h -= 12;
    clock_gun.handAngle = m * 6;              // 分
    clock_gun2.handAngle = h * 30 + m / 60;   // 时
    clock_gun3.handAngle = s * 6;             // 秒
    t_text.innerText = h + ":" + m + ":" + s;
}
```

`setInterval("setHandTime()", 50)` 每 50ms 刷新一次文字和角度。

## 皮肤切换

`changeMode()` 做三件事：

1. 把当前角度同步成时间角度，避免切换时跳变；
2. 第一次切换时调用 `StartTime()`：把 `mb` 的 `opacity` 从 1 每 50ms 减 0.01，约 5 秒淡出；
3. `ChangeImg()` 把各层 `src` 换成 `newTime/` 下的图。

`mode` 是布尔开关：`true` 是时钟模式，`false` 是装饰旋转模式。

## Lerp 过渡

从装饰模式切回时钟模式时，`SwitchToCurrentTime()` 启动四个 `setInterval`，每 10ms 调一次 `LerpRotate()`：

```js
component.current += (-component.current + component.handAngle) * (component.t / (100 * sec));
```

角度以指数方式逼近目标，差值小于 6° 时归零并停止该部件的 lerp。

## 代码地图

| 文件 | 内容 |
| --- | --- |
| `Go.js` 1–20 行 | `ClockComponent`、组件实例、时间变量 |
| `Go.js` 21–60 行 | `RotateImg`、`setHandTime`、`setRotateAccordingDate` |
| `Go.js` 61–90 行 | `gunRotateS()`：注册所有 `setInterval` |
| `Go.js` 91–120 行 | `changeMode()`、`StartTime()`、`LerpRotate()` |
| `Go.js` 121–末尾 | `SwitchToCurrentTime()`、`ChangeImg()` |