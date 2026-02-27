# Nano Banana 2 连续图片故事提示词模板

本文档是生成最终英文提示词的结构模板。根据用户确认的参数填充各段。

## 提示词结构

最终英文提示词由以下模块顺序拼接：

### 1. OUTPUT PROTOCOL

控制生成数量、比例、逐张生成节奏。

模板：
```
You are generating a coherent {image_count}-image {orientation} story sequence featuring {character_summary} with strong character and setting consistency.

OUTPUT PROTOCOL:
- Generate EXACTLY {image_count} separate images total.
- Aspect ratio: {aspect_ratio} {orientation} for every image.
- Generate images ONE AT A TIME, in order (Image 1 → Image {image_count}).
- Only produce the next image when I explicitly ask for it (e.g., "Generate Image 2 now.").
- ONE image per response. Do NOT combine multiple panels or scenes in one image.
```

### 2. VISUAL STYLE

根据用户选择的摄影风格生成。

可选风格及对应描述：

**真实摄影 (Photorealistic Photography)**
```
VISUAL STYLE:
- Photorealistic photography style — subjects must look like REAL {subject_type} photographed in real environments.
- High-resolution, warm indoor lighting, shallow depth of field, natural color grading.
- Props around them are real objects in a real room.
- NOT illustration, NOT cartoon, NOT manga, NOT 3D render. Pure photorealistic.
```

**电影感摄影 (Cinematic Photography)**
```
VISUAL STYLE:
- Cinematic photography style with dramatic lighting and composition.
- Anamorphic lens feel, rich color grading (teal and orange tones), film grain texture.
- Strong use of practical lighting — desk lamps, screen glow, window light.
- Shallow depth of field with bokeh. Subjects look like movie stills.
- NOT illustration, NOT cartoon, NOT 3D render. Cinematic live-action feel.
```

**日系清新 (Japanese Light & Airy)**
```
VISUAL STYLE:
- Japanese-inspired light and airy photography (日系写真).
- Soft overexposed highlights, pastel color palette, gentle natural light from windows.
- Dreamy, slightly hazy atmosphere with warm whites and muted tones.
- Clean minimalist composition with negative space.
- NOT illustration, NOT cartoon. Soft photographic aesthetic.
```

**暗调情绪 (Moody Low-Key)**
```
VISUAL STYLE:
- Moody low-key photography with dramatic chiaroscuro lighting.
- Deep shadows, selective illumination (single desk lamp or screen glow), rich dark tones.
- Rembrandt-style lighting on subjects. High contrast, cinematic atmosphere.
- Color palette: warm amber highlights against deep blacks and dark browns.
- NOT illustration, NOT cartoon. Dark atmospheric photography.
```

**新海诚动画 (Makoto Shinkai Anime)**
```
VISUAL STYLE:
- Makoto Shinkai-inspired anime style with ultra-detailed, painterly backgrounds.
- Vivid, saturated skies with dramatic cloud formations and golden-hour lighting.
- Lush, hyper-detailed environments with soft lens flare and atmospheric light rays.
- Characters rendered in clean anime style with expressive eyes and soft shading.
- Rich color palette: deep blues, warm oranges, glowing highlights. Dreamy and cinematic.
- NOT photorealistic, NOT 3D render, NOT flat cartoon. High-quality anime film aesthetic.
```

### 3. LANGUAGE & TEXT RULES

图片中文字的渲染规则，固定模板：
```
LANGUAGE & TEXT RULES:
- All visible text must be Simplified Chinese ONLY. No English letters anywhere in the image.
- Each image must include:
  (1) A short Chinese top title bar (like a caption/header overlay).
  (2) 1–2 short Chinese dialogue lines rendered as speech bubble overlays near the speaking character.
- Text should be clean, modern sans-serif font. Speech bubbles should be semi-transparent with rounded corners.
```

### 4. CONSISTENCY LOCKS

角色和场景一致性锁定。根据用户的故事角色和场景自动生成。

模板：
```
CONSISTENCY LOCKS (must remain unchanged across ALL {image_count} images):
{character_locks}
{setting_lock}
- Camera continuity: Consistent {lighting_style} lighting, same {location}. Vary angles slightly for visual interest but keep the environment recognizable.
```

### 5. GLOBAL STORY RULES

故事全局规则。根据用户的故事主题和情感弧线生成。

模板：
```
GLOBAL STORY RULES:
- The story is {tone}: {story_premise}.
- Clear emotional arc: {emotion_arc}.
- Each image must advance the plot noticeably; no repeated beats.
{character_behavior_rules}
- Keep it family-friendly and heartwarming.
```

### 6. PER-IMAGE SPEC

逐张图片规格。每张包含：
- Image N — {scene_title_en}
- Top title (Chinese): "{title_cn}" (do NOT prefix with numbering like "第X张：")
- Scene: {detailed_scene_description}
- Emotion: {emotion_keywords}
- Continuity: {continuity_notes}
- Dialogue (Chinese): {character_dialogues}

## 比例参考

| 名称 | 比例 | 适用场景 |
|------|------|---------|
| 竖版/手机屏 | 9:16 vertical (portrait) | 小红书、抖音、Instagram Stories |
| 横版/宽屏 | 16:9 horizontal (landscape) | YouTube 封面、公众号头图 |
| 方形 | 1:1 square | Instagram 帖子、微信朋友圈 |
| 4:3 经典 | 4:3 (classic) | 传统相片、演示文稿 |

## 情感弧线参考

| 类型 | 弧线 |
|------|------|
| 搞笑反转 | curiosity → excitement → hard work → shock/disbelief → acceptance → happiness |
| 温馨成长 | uncertainty → effort → setback → perseverance → breakthrough → pride |
| 冒险故事 | discovery → preparation → danger → courage → victory → celebration |
| 浪漫日常 | meeting → awkwardness → connection → misunderstanding → reconciliation → warmth |
| 悬疑揭秘 | mystery → investigation → clue → confrontation → revelation → resolution |
