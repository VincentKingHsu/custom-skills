# Schema 编写示例

## 标题页 Schema

```ts
const PageSchema = z.object({
  背景色1: z.string().default("#0A0E27"),
  背景色2: z.string().default("#1A1B3A"),
  显示网格: z.boolean().default(true),
  网格透明度: z.number().min(0).max(0.1).default(0.03),
  部分标签: z.object({
    文字: z.string().default("PART 1 · 基础操作"),
    字号: z.number().int().min(12).max(60).default(28),
    颜色: z.string().default("rgba(255,255,255,0.6)"),
  }).default({ 文字: "PART 1 · 基础操作", 字号: 28, 颜色: "rgba(255,255,255,0.6)" }),
  大标题第一行: z.object({
    文字: z.string().default("第一部分：通用AI工具的"),
    字号: z.number().int().min(40).max(160).default(120),
    颜色: z.string().default("#FFFFFF"),
  }).default({ 文字: "第一部分：通用AI工具的", 字号: 120, 颜色: "#FFFFFF" }),
  大标题第二行: z.object({
    文字: z.string().default("基础操作"),
    字号: z.number().int().min(40).max(160).default(120),
    颜色: z.string().default("#48CAE4"),
  }).default({ 文字: "基础操作", 字号: 120, 颜色: "#48CAE4" }),
  图标大小: z.number().int().min(40).max(200).default(120),
  页码: z.string().default("01/19"),
});
```

## 卡片横排 Schema

```ts
const CardSchema = z.object({
  图标: z.string().default("🗨️"),
  标题: z.string().default("对话框"),
  描述: z.string().default("打字输入的地方"),
});

const CardsPageSchema = z.object({
  背景色1: z.string().default("#0A0E27"),
  背景色2: z.string().default("#1A1B3A"),
  显示网格: z.boolean().default(true),
  标题: z.object({
    文字: z.string().default("打开任何 AI 工具，先找这四样"),
    字号: z.number().int().min(24).max(120).default(80),
    颜色: z.string().default("#FFFFFF"),
  }).default({ 文字: "打开任何 AI 工具，先找这四样", 字号: 80, 颜色: "#FFFFFF" }),
  卡片1: CardSchema.default({ 图标: "🗨️", 标题: "对话框", 描述: "打字输入的地方" }),
  卡片2: CardSchema.default({ 图标: "📋", 标题: "对话历史", 描述: "上下文记录" }),
  卡片3: CardSchema.default({ 图标: "📎", 标题: "文件上传", 描述: "喂入资料" }),
  卡片4: CardSchema.default({ 图标: "⚙️", 标题: "模型选择", 描述: "切换不同大脑" }),
  步进1时长: z.number().int().min(100).max(1200).default(600),
  步进2时长: z.number().int().min(100).max(1200).default(600),
  页码: z.string().default("03/19"),
});
```

## 组件读取 Props 示例

```tsx
const Opening: React.FC<Page1Props> = (props) => {
  const {
    背景色1: bg1 = "#0A0E27",
    背景色2: bg2 = "#1A1B3A",
    显示网格: showGrid = true,
    网格透明度: gridOp = 0.03,
    部分标签: _label,
    大标题第一行: _t1,
    大标题第二行: _t2,
    图标大小: iconSize = 120,
    页码: pg = "01/19",
  } = props;

  const frame = useCurrentFrame();
  const label = _label ?? {} as any;
  const t1 = _t1 ?? {} as any;
  const t2 = _t2 ?? {} as any;

  const opacity = interpolate(frame, [0, 30], [0, 1], { extrapolateRight: "clamp" });

  return (
    <Background gradientColors={[bg1, bg2]} showGrid={showGrid} gridOpacity={gridOp}>
      <AbsoluteFill style={{ alignItems: "center", justifyContent: "center" }}>
        <div style={{
          position: "absolute", left: 80, top: 80,
          color: label.颜色 ?? "rgba(255,255,255,0.6)",
          fontSize: label.字号 ?? 28,
        }}>{label.文字 ?? "PART 1 · 基础操作"}</div>

        <div style={{ opacity, textAlign: "center" }}>
          <div style={{ color: t1.颜色 ?? "#FFF", fontSize: t1.字号 ?? 120, fontWeight: 700 }}>
            {t1.文字 ?? "第一部分：通用AI工具的"}
          </div>
          <div style={{ color: t2.颜色 ?? "#48CAE4", fontSize: t2.字号 ?? 120, fontWeight: 700, marginTop: 8 }}>
            {t2.文字 ?? "基础操作"}
          </div>
        </div>

        <PageNumber label={pg} />
        <ProgressBar current={1} total={19} />
      </AbsoluteFill>
    </Background>
  );
};
```
