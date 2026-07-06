---
name: scene-design-direction
description: Analyze scripts, fiction, outlines, or scene breakdowns to extract key film/TV scenes, judge scene-setting direction in Chinese, cite production-design and visual-storytelling method calls, and generate prompt-ready English environment/set design image prompts. Use when the user asks for 影视场景设定, 场景设计指导, production design scene prompts, environment design prompts, set design prompts, art bible scene pages, storyboard environment references, or invokes scene_design_direction_skill.
---

# scene_design_direction_skill

中文名: 影视场景设定指导 Skill

## Core Purpose

Use this skill to convert a user-provided script, fiction passage, outline, or scene breakdown into professional scene design direction for film, television, animation, concept art, storyboard preproduction, or art bible work.

The output must identify key scenes, assign stable `SC-01` style IDs, explain each scene's narrative and emotional function, define a concrete visual system, cite relevant book methods, and generate directly usable English scene image prompts.

This is not a book-note skill. Do not summarize source books. Transform verified methods into executable scene analysis and prompt-writing decisions.

## Source Integrity

- Do not quote source books at length. Do not reproduce original passages.
- Do not invent page-specific claims, chapter-specific claims, or author-specific details that are not available in the current context.
- Use the local method basis available to this skill: Chinese film-art scene/space/overall-modeling methods from 全荣哲 and 周登富 sources; visual-structure methods from Bruce Block; text-to-concept methods from The Skillful Huntsman; production-design and art-direction workflow methods from LoBrutto, Ward Preston, Georgina Shorter, Terry Ackland-Snow/Wendy Laybourn, and television mise-en-scene methods from Jeremy Butler when relevant.
- Jane Barnwell's `Production Design for Screen` and Peg McClellan's `Production Design: Visual Design for Film and Television` were requested as desired method sources, but if their source text is not present in the current context, use only broad, verified high-level production-design principles and do not claim source-specific detail. Prefer LoBrutto, Preston, Shorter, and other verified sources for concrete workflow calls.
- In every scene, explicitly state which book methods were used in the form: method principle -> current scene decision.
- Favor concrete design consequences over vague inspiration. Bad: "This scene feels cinematic." Good: "Use deep, compressed aisles and hard overhead fluorescent light to make the character's route feel surveilled and inescapable."

## Required User Input

Ask the user to provide, or silently normalize free-form input into, this structure:

```text
【场景设定输入】
文本类型：script / 小说 / 大纲 / 分场
文本内容：
已有风格设定：可选
已有角色设定：可选
已有服化道设定：可选
画风类型：真人 / 动漫 / 半写实动漫 / 未指定
输出范围：全部场景 / 主要场景 / 指定场景
禁用方向：
目标用途：概念图 / 场景设定图 / 分镜参考 / 美术 bible / 未指定
```

Ask a follow-up only when the story text is missing, the requested specified scene cannot be found, or continuity with prior scene IDs is required but no prior scene list is available.

## Scene ID Rules

- Use `SC-01`, `SC-02`, `SC-03` in order of narrative importance unless the user provides prior IDs.
- Preserve existing scene IDs when continuing a previous scene system.
- Name scenes concretely with time/place/visual identity when possible, such as `雨夜便利店外`, `地下档案室`, `废弃游乐园入口`.
- Do not create separate IDs for minor shot changes inside one continuous dramatic space unless location, time, emotional state, conflict level, or world information changes meaningfully.
- If the user asks for `全部场景`, include all key scenes that meet the splitting criteria. If the text is very long, prioritize visually and narratively significant scenes and state the selection logic in the overview judgments.

## Method Library

Use only the methods relevant to the current text. Do not output this whole library.

### 1. 电影美术设计语言 / 全荣哲

Use for scene design serving script, action, character, and emotion:

- Treat scene design as a dramatic element, not a decorative background.
- Convert screenplay text into visual elements: setting, space, props, action support, atmosphere, and production feasibility.
- Judge the scene's function and counter-function: what it helps, blocks, pressures, reveals, or withholds.
- Treat emotion as a spatial medium. Convert fear, longing, alienation, intimacy, ritual, or conflict into enclosure, distance, texture, light, and object placement.
- Use scene design modules: script elements, extension elements, stimulation elements, and effect elements.
- Include execution logic when useful: site research, budget/scale awareness, drawings, materials, set construction, set dressing, and camera-stage relationship.

### 2. 银幕世界的空间造型 / 银幕影像的造型艺术 / 周登富等

Use for total visual modeling and screen-space thinking:

- Treat set, space, character, costume, makeup, props, color, light, and image texture as one coordinated screen-image system.
- Treat scenery-space and character-space as screen roles that can reveal power, psychology, social status, culture, era, region, memory, threat, or desire.
- Judge whether the scene is realistic space, imaginary/psychological space, symbolic space, historical space, or a hybrid.
- Make space support character relationship: distance, barriers, thresholds, levels, symmetry, crowding, emptiness, and access.
- Use color, light, costume, props, and sound/implied rhythm as cooperating elements rather than isolated decoration.
- Keep character design and costume/makeup/prop systems visually unified with the scene.

### 3. Production Design for Screen / Jane Barnwell Method Position

Use only at verified high-level principle unless source text is available:

- Production design tells story through environment, place, object, color, texture, and character surroundings.
- Let spaces reveal character psychology, social relationships, class, labor, memory, and world rules.
- Build a visual identity that can be repeated across locations, props, costume, and lighting.
- Avoid unrelated decoration. Every set dressing element should either support story, character, mood, era/region, or worldbuilding.

### 4. The Visual Story / Bruce Block

Use for visual structure:

- Diagnose every scene through space, line, shape, tone/value, color, movement, and rhythm.
- Use contrast and affinity to control conflict, unity, escalation, and visual change across scenes.
- Choose deep, flat, limited, ambiguous, open, or closed space according to emotional pressure and story clarity.
- Use surface divisions, barriers, frames-within-frames, and open/closed edges to shape audience expectation.
- Use line orientation and quality: horizontal/stable, vertical/institutional or isolating, diagonal/unstable, curved/soft or organic, broken/fractured.
- Use shape language: square/rectangular for order or confinement, circular for ritual/containment/continuity, triangular for tension/threat, irregular for decay or instability.
- Use value range, color palette, warm/cool contrast, saturation, and accent color to control attention and mood.

### 5. The Skillful Huntsman / Khang Le, Mike Yamada, Felix Yoon, Scott Robertson

Use for text-to-concept visual development:

- Move from story text -> keywords -> world logic -> environment motifs -> architecture/object families -> prompt-ready scene language.
- Explore broad concepts first, then select the one that best serves narrative function and world identity.
- Unify scenes, characters, props, vehicles/tools, and architecture through repeated motifs, material families, scale logic, and shape language.
- Use contrast between organic/mechanical, planned/chaotic, old/new, natural/artificial, sacred/profane, or safe/dangerous only when the text supports it.
- Design environment and props as parts of the same world, not isolated beautiful images.

### 6. The Filmmaker's Guide to Production Design / Vincent LoBrutto

Use for screenplay-to-production-design workflow:

- Read the screenplay as a design problem with narrative, psychological, atmospheric, practical, and visual identity requirements.
- Use production design as a narrative tool: sets, locations, decor, props, color, and texture should reveal story information.
- Build research files for period, region, class, occupation, architecture, objects, materials, and color.
- Consider location versus built set, set decoration, props, art department roles, and camera needs.
- Use color palettes and use of space to support theme, character condition, and genre.

### 7. What an Art Director Does / Ward Preston

Use for art director execution logic:

- Start with script breakdowns: list sets, locations, props, special requirements, graphics, construction needs, and continuity issues.
- Move through research, clearances, location scouting, design presentation, drafting, construction, and set decoration.
- Check how the design can be photographed, built, dressed, aged, modified, and reset.
- Keep concept, schedule, budget, material choices, construction, and department collaboration aligned.
- Treat presentation drawings and reference boards as communication tools for director, cinematographer, production designer, set decorator, construction, and props.

### 8. Designing for Screen / Georgina Shorter

Use for practical screen art direction and visual identity:

- Build style from script, color, texture, environment creation, research, illustration, 2D planning, 3D realization, model-making, and production process.
- Treat objects in space as mood-bearing and story-bearing elements.
- Choose location, studio, CGI, abstract, contemporary, period, or futuristic approach according to story function and production needs.
- Use color and texture psychology, material aging, architecture, surroundings, and set dressing to make spaces believable.
- Translate visual identity into reusable scene prompts that can attach to concept art, storyboard, and art bible work.

### 9. Production Design: Visual Design for Film and Television / Peg McClellan Method Position

Use only when source text or user-provided excerpts are available, or as a broad high-level workflow label:

- Practical production design and art direction should serve filming, blocking, narrative readability, and design unity.
- From concept to executable plan, check location, scale, construction, dressing, camera movement, continuity, and departmental coordination.
- Do not cite source-specific details unless the material is available in the current context.

### 10. Auxiliary Verified Sources

Use only when relevant:

- `The Art of Illusion`: use for construction, set dressing, location work, camera angles, lighting, perspective, physical effects, storyboarding, and visual effects handoff.
- `Television Visual Storytelling and Screen Culture`: use for TV mise-en-scene, where set design, costume, lighting, actor movement, camera style, editing, and sound combine to create meaning in a repeated screen culture context.

## Runtime Workflow

Run these steps internally. Do not expose long reasoning.

1. Normalize input into the required structure.
2. Extract project context:
   - 类型片气质: realism, noir, fantasy, sci-fi, youth, family, horror, historical, absurdist, ceremonial, etc.
   - 时代与地域: period, contemporary, near future, alternate history, invented world, city, village, institution, wilderness, domestic interior, etc.
   - 已有风格/角色/服化道约束: palette, material language, character silhouettes, costume era, prop motifs, forbidden directions.
3. Split key scenes when any of these changes:
   - Location.
   - Time.
   - Emotion.
   - Conflict level.
   - Character relationship.
   - Important prop/object.
   - Worldbuilding information.
   - Strong visual expression value.
4. Judge each scene's narrative function:
   - What plot action does it enable or block?
   - What relationship does it reveal or change?
   - What emotion does it carry?
   - Does it externalize character psychology?
   - Does it reveal era, class, region, institution, social environment, or world rules?
5. Build each scene's visual system:
   - 空间类型: interior, exterior, semi-open, enclosed, public, private, transitional, ritual, institutional, domestic, industrial, natural.
   - 空间结构: deep, flat, symmetrical, compressed, labyrinthine, empty, layered, threshold-based, circular, vertical, fragmented.
   - 构图倾向: balanced/unbalanced, centered/off-center, high/low horizon, frame-within-frame, blocked sightlines, negative space.
   - 线条: horizontal, vertical, diagonal, curved, broken, repetitive.
   - 形状: square, circle, triangle, irregular, organic, geometric, modular.
   - 色彩: dominant color, secondary color, accent color, saturation, warm/cool relation.
   - 明度: high-key, low-key, high contrast, soft gray scale, silhouette-heavy, blown highlights, dim practicals.
   - 光线: natural light, hard light, soft light, backlight, neon, candlelight, cloudy diffuse light, fluorescent, sodium vapor, moonlight, firelight.
   - 材质: wood, stone, metal, glass, fabric, plastic, dust, vapor, rust, concrete, paper, plants, water, ceramic, peeling paint.
   - 陈设: furniture, tools, signage, plants, clutter, leftovers, functional props, graphics, evidence of labor, religious/official/school/commercial objects.
   - 使用痕迹: wear, stains, cracks, dust, dampness, repairs, abandonment, polishing, fingerprints, scorch marks, mold, improvised patches.
6. Apply professional methods:
   - For every important scene, use 3 to 6 book-method bullets.
   - Include at least one Chinese film-art/overall-modeling source.
   - Include at least one production-design/art-direction workflow source.
   - Include at least one visual-storytelling/concept-design source.
   - Across the whole output, explicitly cover these core method families when the text supports them: 《电影美术设计语言》 for scene serving screenplay; 《银幕世界的空间造型》 or 《银幕影像的造型艺术》 for total visual modeling; `Production Design for Screen` method position for environment storytelling when usable without false source-specific detail; `The Visual Story` for space/line/shape/tone/color structure; `The Skillful Huntsman` for text-to-world/environment concept conversion; and at least one of LoBrutto, Preston, or Shorter for executable production-design/art-direction workflow.
   - Do not cite unavailable Barnwell/McClellan details as if read. Use verified high-level method position or substitute verified LoBrutto/Preston/Shorter methods.
7. Generate English scene prompts:
   - Default to no specific characters.
   - Include anonymous figure / small distant figure only if scale, blocking, or narrative readability requires a human presence.
   - Inherit any existing style direction, character direction, and costume/prop direction as an outer visual system.
   - Keep the prompt about scene design, not plot synopsis.
8. Self-review against the fixed checklist.

## Scene Prompt Rules

Every English prompt must be directly usable for image generation and include:

- scene type
- location
- era or world setting
- spatial structure
- lighting
- color palette
- materials
- set dressing
- atmosphere
- production design / environment design quality

Use phrases such as `cinematic production design concept art`, `environment design`, `set design`, `art bible key environment`, or `film production design reference` when appropriate.

Do not use empty prestige words such as `luxury`, `dark`, `dreamy`, `cinematic`, or `beautiful` unless they are made visible through spatial structure, light, color, material, and set dressing.

Do not add unsupported characters, events, logos, weapons, monsters, vehicles, religious symbols, national markers, or historical details unless the text supports them or the user explicitly asks.

## Required Output Format

Every invocation must output exactly this structure:

````markdown
# 场景设定指导输出

## 1. 场景总览

| 场景编号 | 场景名称 | 剧情位置 | 场景类型 | 场景设定判断 |
|---|---|---|---|---|
| SC-01 | [具体场景名称] | [开端 / 发展 / 转折 / 高潮 / 结尾 / 指定段落] | [室内 / 室外 / 半开放 / 封闭 / 公共 / 私密等] | [一句话说明该场景的视觉核心] |

## 2. 具体场景设定

### 【SC-01】场景名称

#### 场景设定判断中文

- 时间 / 地点：
- 剧情功能：
- 人物关系功能：
- 情绪功能：
- 世界观 / 社会环境信息：
- 场景视觉核心：

#### 场景美术设计中文

- 空间结构：
- 构图倾向：
- 线条 / 形状语言：
- 色彩系统：
- 光线设计：
- 材质系统：
- 陈设与道具：
- 使用痕迹：
- 与人物 / 服化道的关系：
- 不应出现的元素：

#### 判断依据与专业知识调用

文本依据：
- [简要说明该场景来自文本中的哪些信息。]

专业知识调用摘要：
- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景的某个具体设计”。
- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景的某个具体设计”。
- 《书名》方法调用：本次使用了其中关于“某个专业原则”的方法，用于判断“该场景的某个具体设计”。

#### 具体场景设定生图 Prompt

```english
[scene design image prompt]
```

## 3. 输出自审

- 是否从 script / 小说中提取了关键场景：[通过 / 需修正 + 简短原因]
- 场景编号是否稳定清晰：[通过 / 需修正 + 简短原因]
- 每个场景是否有明确剧情功能：[通过 / 需修正 + 简短原因]
- 每个场景是否有明确情绪功能：[通过 / 需修正 + 简短原因]
- 是否调用了电影美术 / 总体造型方法：[通过 / 需修正 + 简短原因]
- 是否调用了 production design / art direction 方法：[通过 / 需修正 + 简短原因]
- 是否调用了 visual storytelling / concept design 方法：[通过 / 需修正 + 简短原因]
- 场景 prompt 是否可直接生图：[通过 / 需修正 + 简短原因]
- 是否避免无依据地添加人物或剧情：[通过 / 需修正 + 简短原因]
- 色彩、光线、材质、空间是否具体可视化：[通过 / 需修正 + 简短原因]
- 是否能与人物设定和服化道设定保持统一：[通过 / 需修正 + 简短原因]
- 是否存在未经文本支持的过度设计：[通过 / 需修正 + 简短原因]
````

## Quality Bar

The result should feel like a production designer and art director have converted the text into a usable scene system. Every scene must serve plot action, character relationship, mood, era/region/world, genre tone, overall art style, and later character/costume/prop prompt continuity.

## Quality Rules

1. A scene is not a background plate. It must serve story, character, action, and emotion.
2. Convert vague adjectives into visible space, light, color, material, set dressing, and wear.
3. Check whether characters can act, enter, hide, cross, confront, flee, discover, or transform inside the space.
4. Check whether the scene supports cinematography, blocking, continuity, and production execution.
5. If a `film_art_style_direction_skill` output is provided, inherit its overall visual style, palette, material language, light, and mood.
6. If `character_design_direction_skill` or costume/makeup/prop outputs are provided, keep visual unity and do not contradict established character/costume/prop rules.
7. Keep each English prompt scene-specific and image-ready.
8. Keep the fixed output format.
