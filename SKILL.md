---
name: nano-banana-story-gen
description: "Nano Banana 2 连续图片故事提示词生成器。通过交互式三阶段引导（参数确认、中文故事大纲、完整英文提示词），帮助用户生成可直接粘贴到 Nano Banana 2 中逐张生成连续故事组图的英文提示词。触发词包括 nano banana、连续生成、故事组图、图片故事提示词、生成故事图。适用于需要在 Nano Banana 2 中创建多图连续叙事（如小红书图文、短视频分镜、社交媒体故事）的场景。"
---

# Nano Banana 2 连续故事提示词生成器

为 Nano Banana 2 生成连续图片故事的英文提示词。通过三阶段交互引导用户完成从构思到提示词的完整流程。

## 工作流程

```
阶段一：参数确认 → 阶段二：中文故事大纲 → 阶段三：完整英文提示词
```

严格按顺序执行，每个阶段完成后等待用户确认再进入下一阶段。

---

## 阶段一：参数确认

使用 AskUserQuestion 工具一次性向用户确认以下参数（合并为最多 4 个问题）。如果用户在初始消息中已提供部分信息，跳过已知参数，只确认缺失项。

### 需确认的参数

**1. 故事主题（如用户未提供）**
- 直接向用户询问想讲什么故事（角色、场景、核心创意）

**2. 生成数量**
- 4 张（短故事）
- 6 张（标准故事）— 推荐
- 8 张（长故事）

**3. 摄影风格**
- 真实摄影 (Photorealistic) — 暖色调室内光，浅景深，真实照片质感 — 推荐
- 电影感 (Cinematic) — 变形镜头感，青橙色调，电影胶片质感
- 日系清新 (Japanese Light & Airy) — 柔和过曝高光，粉彩色调，梦幻通透
- 暗调情绪 (Moody Low-Key) — 戏剧性明暗对比，深色氛围，单灯照明
- 新海诚动画 (Makoto Shinkai Anime) — 精细背景，梦幻光影，饱和天空色彩，动画电影质感

**4. 图片比例**
- 9:16 竖版 — 小红书/抖音/Instagram Stories — 推荐
- 16:9 横版 — YouTube封面/公众号头图
- 1:1 方形 — Instagram帖子/微信朋友圈
- 4:3 经典 — 传统相片/演示文稿

---

## 阶段二：中文故事大纲

用户确认参数后，加载 `references/prompt_template.md` 获取情感弧线参考，然后根据故事主题创作中文大纲。

### 大纲输出格式

```markdown
# 故事大纲：{故事标题}

**参数：** {N}张 | {摄影风格} | {比例}

## 角色设定
- **角色A（{称呼}）**：{详细外观描述：品种/类型、体型、毛色/肤色、眼睛颜色、标志性特征}
- **角色B（{称呼}）**：{详细外观描述}

## 场景设定
{主场景描述，包括关键道具、灯光氛围、随剧情变化的道具线索}

## 情感弧线
{emotion1} → {emotion2} → ... → {final_emotion}

## 分镜

### {中文场景名}
- **画面：** {场景描述，3-4句话}
- **情绪：** {情绪关键词}
- **对白：**
  - {角色A称呼}："{台词，不超过15字}"
  - {角色B称呼}："{台词，不超过15字}"

### {中文场景名}
...（每张都完整列出）
```

### 创作原则

1. **角色描述具体化** — 包含足够视觉特征使模型在多张图中保持一致外观
2. **场景递进** — 每张有明显的情节推进，不允许重复节拍
3. **对白精炼** — 每句不超过 15 字，口语化，有性格感
4. **情感弧线完整** — 起承转合清晰
5. **道具连续性** — 标注随剧情变化的环境细节
6. **角色行为真实** — 动物角色保持自然行为（猫用爪子拍键盘，不会双手握物站立）
7. **对白气泡** — 对白使用气泡方式呈现，气泡需紧贴说话角色附近

大纲生成后展示给用户并询问：**"大纲满意吗？如果需要调整请告诉我，确认后我将生成完整的英文提示词。"**

---

## 阶段三：完整英文提示词

用户确认大纲后，加载 `references/prompt_template.md` 获取各模块模板，将大纲转化为完整英文提示词。

### 提示词模块结构（按顺序拼接）

**模块 1 — OUTPUT PROTOCOL**
```
You are generating a coherent {N}-image {orientation} story sequence featuring {角色概述} with strong character and setting consistency.

OUTPUT PROTOCOL:
- Generate EXACTLY {N} separate images total.
- Aspect ratio: {比例} {orientation} for every image.
- Generate images ONE AT A TIME, in order (Image 1 → Image {N}).
- Only produce the next image when I explicitly ask for it.
- ONE image per response. Do NOT combine multiple panels or scenes in one image.
```

**模块 2 — VISUAL STYLE**
根据用户选择的摄影风格，从 `references/prompt_template.md` 中对应的风格描述模板填充。

**模块 3 — LANGUAGE & TEXT RULES（固定）**
```
LANGUAGE & TEXT RULES:
- All visible text must be Simplified Chinese ONLY. No English letters anywhere in the image.
- Each image must include:
  (1) A short Chinese top title bar (like a caption/header overlay).
  (2) 1–2 short Chinese dialogue lines rendered as speech bubble overlays near the speaking character.
- Text should be clean, modern sans-serif font. Speech bubbles should be semi-transparent with rounded corners.
```

**模块 4 — CONSISTENCY LOCKS**
将大纲中的角色设定和场景设定翻译为详细的英文描述，确保每个角色有 3-5 个可识别的视觉特征。

**模块 5 — GLOBAL STORY RULES**
将故事基调、情感弧线、角色行为规则翻译为英文。

**模块 6 — PER-IMAGE SPEC**
逐张转化，每张格式：
```
Image {N} — {English Scene Title}
Top title (Chinese): "{中文标题}"
Scene: {3-5句详细英文场景描述}
Emotion: {英文情绪关键词}
Continuity: {与前一张的连续性说明}
Dialogue (Chinese):
{角色称呼}："{中文台词}"
{角色称呼}："{中文台词}"
```

### 撰写原则

1. 场景描述用具体、画面感强的英文，避免抽象表述
2. 角色一致性锁定包含足够视觉特征
3. 对白保持中文原文不翻译
4. 所有 placeholder 必须填充完整，不留 `{variable}` 标记

### 输出格式

将完整英文提示词包裹在 ` ```text ` 代码块中，然后附加使用说明：

```markdown
## 使用方式

1. 将上面的英文提示词完整复制粘贴给 Nano Banana 2
2. 在末尾加上：**"Generate Image 1 now."**
3. 每生成一张后，回复：**"Generate Image {N} now."**，以此类推到 Image {总数}
4. 如果角色不一致，可追加提醒："Remember: {角色一致性关键词}"
```

---

## 注意事项

- 与用户沟通全程使用**中文**
- 最终提示词主体使用**英文**，仅对白和标题保留中文
- 不要在提示词中出现任何未填充的 placeholder
- 如果用户要求修改大纲或提示词，直接进行调整后重新输出完整版本
