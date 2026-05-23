---
name: parameters
description: RV 参数系统 — 零硬编码、Zod Schema 中文分组、每元素可调、保存/载入
metadata:
  tags: parameters, zod, schema, rv
---

# RV 参数系统

## 核心铁律：零硬编码

任何视觉值（文字、颜色、大小、位置、动画速度）**禁止**在组件中直接写死。全部从 Zod Schema props 读取。

```tsx
// ❌ 禁止
<h1 style={{ fontSize: 52, color: "#fff" }}>标题</h1>

// ✅ 必须
const t = _标题 ?? {} as any;
<h1 style={{ fontSize: t.字号 ?? 52, color: t.颜色 ?? "#fff" }}>{t.文字 ?? "标题"}</h1>
```

## 安装 Zod

如果项目未安装 `zod` 和 `@remotion/zod-types`：

```bash
npm i zod @remotion/zod-types
```

## Schema 结构

### 标准页面 Schema（中文分组，完整默认值）

```ts
import { z } from "zod";

export const MyPageSchema = z.object({
  // 背景（每个页面必须有）
  背景色1: z.string().default("#0A0E27"),
  背景色2: z.string().default("#1A1B3A"),
  显示网格: z.boolean().default(true),
  网格透明度: z.number().min(0).max(0.1).default(0.03),

  // 标题组
  标题: z.object({
    文字: z.string().default("默认标题"),
    颜色: z.string().default("#FFFFFF"),
    字号: z.number().int().min(12).max(80).default(32),
  }).default({ 文字: "默认标题", 颜色: "#FFFFFF", 字号: 32 }),

  // 页码
  页码: z.object({ 标注: z.string().default("01/19") }).default({ 标注: "01/19" }),
});

export type MyPageProps = z.infer<typeof MyPageSchema>;
```

### `.default()` 铁律

每个嵌套 `z.object()` 必须用 `.default({ key: value, ... })` 提供**完整默认值**，不能空：

```ts
// ✅ 正确
z.object({ 文字: z.string().default("你好"), 字号: z.number().default(32) })
  .default({ 文字: "你好", 字号: 32 })

// ❌ 错误 — TS 类型报错
z.object({ 文字: z.string().default("你好"), 字号: z.number().default(32) })
  .default({})
```

### 可复用组件 Schema

```ts
// Logo 配置
const LogoSettings = z.object({
  文件: z.string().default("logos/default.png"),
  名称: z.string().default("Logo"),
  大小: z.number().int().min(10).max(200).default(50),
  字号: z.number().int().min(8).max(36).default(12),
  X偏移: z.number().int().min(-300).max(300).default(0),
  Y偏移: z.number().int().min(-300).max(300).default(0),
});

// 使用时提供完整默认值
Logo1: LogoSettings.default({ 文件: "logos/a.png", 名称: "A", 大小: 50, 字号: 12, X偏移: 0, Y偏移: 0 }),
```

### 每个元素必须暴露的属性

| 元素 | 必须暴露 |
|------|---------|
| 文字 | 内容、字号、颜色 |
| 图片/Logo | 文件路径、大小、X偏移、Y偏移 |
| 角色 | 大小、XY偏移、表情(大小/XY/显隐) |
| 背景 | 渐变色1/2、网格显隐/透明度 |
| 卡片/容器 | 标题文字、描述、大小 |

## 组件写法

### 从嵌套 Props 取值（加 `??` 容错）

```tsx
export const MyPage: React.FC<MyPageProps> = ({
  背景色1: bg1, 背景色2: bg2, 显示网格: showGrid, 网格透明度: gridOp,
  标题: _标题,
  页码: {标注: pageNum} = {标注: "01/19"},
}) => {
  const t = _标题 ?? {} as any;
  const titleText  = t.文字 ?? "默认";
  const titleSize  = t.字号 ?? 32;
  const titleColor = t.颜色 ?? "#FFFFFF";

  return (
    <Background gradientColors={[bg1, bg2]} showGrid={showGrid} gridOpacity={gridOp}>
      <div style={{ color: titleColor, fontSize: titleSize }}>{titleText}</div>
    </Background>
  );
};
```

注意：
- 深层嵌套用 `_` 前缀重命名（`_标题`），避免与本地变量冲突
- 每个取值链 `prop?.sub?.field ?? defaultValue`
- 浅层字段可直接用，深层必须加 `?.` 和 `??`

## 注册到 Root.tsx

```tsx
import { Composition } from "remotion";
import { MyPage, MyPageSchema } from "./scenes/MyPage";

<Composition
  id="Page1-MyPage"
  component={MyPage}
  durationInFrames={300}
  fps={30}
  width={1920}
  height={1080}
  schema={MyPageSchema}
  defaultProps={MyPageSchema.parse({})}
/>
```

## 保存/载入预设

RV Studio 启动后在 Props 面板上方有两个按钮：

- **💾 保存预设** — 下载当前页面所有 Props 为 JSON 文件
- **📂 载入预设** — 选择 JSON 文件载入

预设 JSON 结构即 Schema 的 `defaultProps` 格式，可直接用文本编辑器编辑。

## 颜色选择器

```ts
import { zColor } from "@remotion/zod-types";
// 使用：zColor() 替代 z.string()
```

RV 当前用 `z.string()` 输入 hex 色值（`#FFFFFF` 格式）。如已安装 `@remotion/zod-types`，可用 `zColor()` 获得颜色选择器。
