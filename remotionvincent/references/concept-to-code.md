# 动画概念 → Remotion 代码映射

课程脚本使用感官语言描述动画。此文档提供翻译参考。

## 入场动画

| 脚本描述 | Remotion 实现 |
|---------|--------------|
| 「舒缓淡入，约 1 秒」 | `interpolate(frame, [0, 30], [0, 1], { extrapolateRight: "clamp" })` |
| 「快速淡入」 | `interpolate(frame, [0, 10], [0, 1], { extrapolateRight: "clamp" })` |
| 「弹跳出现」 | `spring({ frame, fps: 30, config: { damping: 20 } })` |
| 「从上方落入」 | `interpolate(frame, [0, 25], [-100, 0], { extrapolateRight: "clamp" })` + 淡入 |
| 「从右侧滑入」 | `interpolate(frame, [0, 30], [300, 0], { extrapolateRight: "clamp" })` + 淡入 |
| 「从左侧滑入」 | `interpolate(frame, [0, 30], [-300, 0], { extrapolateRight: "clamp" })` + 淡入 |
| 「从下方升入」 | `interpolate(frame, [0, 30], [100, 0], { extrapolateRight: "clamp" })` + 淡入 |
| 「放大淡入」 | `interpolate(frame, [0, 30], [0.85, 1], ...)` + 淡入 |

## 序列动画

| 脚本描述 | Remotion 实现 |
|---------|--------------|
| 「从左到右依次亮起，间隔半秒」 | 元素 i 的动画起始帧 = i × 15 |
| 「逐个浮现，每个延迟约 1 秒」 | 元素 i 的动画起始帧 = i × 30 |
| 「依次淡入」 | 同上，控制 opacity |

## 循环动画（持续效果）

| 脚本描述 | Remotion 实现 |
|---------|--------------|
| 「呼吸灯式明暗渐变，周期约 2 秒」 | `opacity = 0.5 + Math.sin(frame * Math.PI / 30) * 0.5` |
| 「脉冲发光」 | `scale = 1 + Math.sin(frame * 0.15) * 0.05` |
| 「缓慢漂浮」 | `translateY = Math.sin(frame * 0.05) * 10` |
| 「持续旋转」 | `rotate = frame * 0.5` |

## 过渡/消失

| 脚本描述 | Remotion 实现 |
|---------|--------------|
| 「慢慢变灰缩小到角落」 | opacity 从 1→0.5、scale 从 1→0.7、颜色向灰色过渡 |
| 「直接消失」 | opacity 从 1→0 |
| 「向上滚出」 | translateY 值逐渐增大 + opacity 降低 |
