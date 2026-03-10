---
name: baoyu-xhs-images
description: 可生成包含10种视觉风格、8种布局的小红书（Xiaohongshu）信息图系列，将内容拆分为1-10张专为提升小红书互动量优化的卡通风格图片。当用户提及“小红书图片”“XHS图片”“RedNote信息图”“小红书种草”，或需要面向中国平台的社交媒体信息图时，可使用本工具。
tags: xiaohongshu-infographics, content-generation, visual-style-customization, social-media-tool,
  workflow-management
tags_cn: 小红书信息图生成, 内容生成, 视觉风格定制, 社交媒体工具, 工作流管理
---

# 小红书信息图系列生成工具

将复杂内容拆分为吸睛的小红书信息图系列，支持多种风格选项。

## 使用方法

```bash
# 根据内容自动选择风格和布局
/baoyu-xhs-images posts/ai-future/article.md

# 指定风格
/baoyu-xhs-images posts/ai-future/article.md --style notion

# 指定布局
/baoyu-xhs-images posts/ai-future/article.md --layout dense

# 同时指定风格和布局
/baoyu-xhs-images posts/ai-future/article.md --style notion --layout list

# 直接输入内容
/baoyu-xhs-images
[paste content]

# 带选项的直接输入
/baoyu-xhs-images --style bold --layout comparison
[paste content]
```

## 选项

| 选项 | 描述 |
|--------|-------------|
| `--style <name>` | 视觉风格（查看风格库） |
| `--layout <name>` | 信息布局（查看布局库） |

## 两个维度

| 维度 | 控制项 | 可选值 |
|-----------|----------|---------|
| **风格（Style）** | 视觉美学：色彩、线条、装饰 | cute, fresh, warm, bold, minimal, retro, pop, notion, chalkboard, study-notes |
| **布局（Layout）** | 信息结构：密度、排列方式 | sparse, balanced, dense, list, comparison, flow, mindmap, quadrant |

风格与布局可自由组合。示例：`--style notion --layout dense` 可生成具有高信息密度的知性风知识卡片。

## 风格库

| 风格 | 描述 |
|-------|-------------|
| `cute`（默认） | 甜美可爱、少女风——小红书经典美学风格 |
| `fresh` | 清新干净、自然风 |
| `warm` | 温馨友好、亲和力强 |
| `bold` | 冲击力强、吸睛度高 |
| `minimal` | 极简精致、高级感 |
| `retro` | 复古怀旧、潮流感 |
| `pop` | 活力四射、视觉冲击力强 |
| `notion` | 极简手绘线条、知性风 |
| `chalkboard` | 黑板彩色粉笔效果、教育感 |
| `study-notes` | 真实手写笔记风格：蓝笔+红批注+黄荧光笔 |

详细风格定义：`references/presets/<style>.md`

## 布局库

| 布局 | 描述 |
|--------|-------------|
| `sparse`（默认） | 信息极简、视觉冲击力拉满（1-2个要点） |
| `balanced` | 标准内容布局（3-4个要点） |
| `dense` | 高信息密度、知识卡片风格（5-8个要点） |
| `list` | 枚举与排名格式（4-7项内容） |
| `comparison` | 并列对比布局 |
| `flow` | 流程与时间线布局（3-6个步骤） |
| `mindmap` | 中心放射状思维导图布局（4-8个分支） |
| `quadrant` | 四象限/环形分区布局 |

详细布局定义：`references/elements/canvas.md`

## 自动选择规则

| 内容信号 | 推荐风格 | 推荐布局 |
|-----------------|-------|--------|
| 美妆、时尚、可爱、少女、粉色 | `cute` | sparse/balanced |
| 健康、自然、干净、清新、有机 | `fresh` | balanced/flow |
| 生活、故事、情感、感受、温暖 | `warm` | balanced |
| 警告、重要、必须、关键 | `bold` | list/comparison |
| 专业、商务、优雅、简洁 | `minimal` | sparse/balanced |
| 经典、复古、老旧、传统 | `retro` | balanced |
| 有趣、激动、惊叹、惊艳 | `pop` | sparse/list |
| 知识、概念、生产力、SaaS | `notion` | dense/list |
| 教育、教程、学习、教学、课堂 | `chalkboard` | balanced/dense |
| 笔记、手写、学习指南、知识、真实、照片 | `study-notes` | dense/list/mindmap |

## 大纲策略

针对不同内容目标，提供三种差异化的大纲策略：

### 策略A：故事驱动型

| 维度 | 描述 |
|--------|-------------|
| **核心思路** | 以个人经历为主线，优先打造情感共鸣 |
| **特点** | 从痛点切入，展示前后变化，真实感强 |
| **适用场景** | 测评、个人分享、蜕变故事 |
| **结构** | 钩子 → 问题 → 发现 → 体验 → 结论 |

### 策略B：信息密集型

| 维度 | 描述 |
|--------|-------------|
| **核心思路** | 价值优先，高效传递信息 |
| **特点** | 结构清晰、要点明确、专业可信度高 |
| **适用场景** | 教程、对比、产品测评、清单 |
| **结构** | 核心结论 → 信息卡片 → 优缺点 → 推荐 |

### 策略C：视觉优先型

| 维度 | 描述 |
|--------|-------------|
| **核心思路** | 以视觉冲击力为核心，文字极简 |
| **特点** | 大尺寸图片、氛围感强、瞬间吸引注意力 |
| **适用场景** | 高审美产品、生活方式、情绪向内容 |
| **结构** | 主视觉图 → 细节展示 → 生活场景 → 行动号召（CTA） |

## 文件结构

每个会话会创建一个独立目录，目录名由内容slug生成：

```
xhs-images/{topic-slug}/
├── source-{slug}.{ext}             # 源文件（文本、图片等）
├── analysis.md                     # 深度分析+待确认问题
├── outline-strategy-a.md           # 策略A：故事驱动型
├── outline-strategy-b.md           # 策略B：信息密集型
├── outline-strategy-c.md           # 策略C：视觉优先型
├── outline.md                      # 最终选定/合并的大纲
├── prompts/
│   ├── 01-cover-[slug].md
│   ├── 02-content-[slug].md
│   └── ...
├── 01-cover-[slug].png
├── 02-content-[slug].png
└── NN-ending-[slug].png
```

**Slug生成规则**:
1. 从内容中提取主题关键词（2-4个词，短横线分隔格式）
2. 示例："AI工具推荐" → `ai-tools-recommend`

**冲突解决**:
如果`xhs-images/{topic-slug}/`已存在：
- 追加时间戳：`{topic-slug}-YYYYMMDD-HHMMSS`
- 示例：`ai-tools`已存在 → `ai-tools-20260118-143052`

**源文件处理**:
将所有源文件复制并重命名为`source-{slug}.{ext}`：
- 支持`source-article.md`、`source-photo.jpg`等格式
- 支持多源文件：文本、图片、会话中的文件

## 工作流

### 进度检查清单

复制以下内容跟踪进度：

```
小红书信息图制作进度:
- [ ] 步骤0：检查偏好设置（EXTEND.md） ⛔ 阻塞项
  - [ ] 已找到 → 加载偏好设置 → 继续
  - [ ] 未找到 → 运行首次设置 → 必须在步骤1前完成
- [ ] 步骤1：内容分析 → analysis.md
- [ ] 步骤2：确认1 - 内容理解 ⚠️ 必填
- [ ] 步骤3：生成3种大纲+风格变体
- [ ] 步骤4：确认2 - 大纲&风格&元素选择 ⚠️ 必填
- [ ] 步骤5：生成图片（按顺序）
- [ ] 步骤6：完成报告
```

### 流程示意图

```
输入 → [步骤0：偏好设置] ─┬─ 已找到 → 继续
                               │
                               └─ 未找到 → 首次设置 ⛔ 阻塞项
                                              │
                                              └─ 完成设置 → 保存EXTEND.md → 继续
                                                                                      │
        ┌───────────────────────────────────────────────────────────────────────────┘
        ↓
分析 → [确认1] → 3种大纲 → [确认2：大纲+风格+元素] → 生成图片 → 完成
```

### 步骤0：加载偏好设置（EXTEND.md） ⛔ 阻塞项

**目的**：加载用户偏好或运行首次设置。

**关键注意事项**：如果未找到EXTEND.md，必须先完成首次设置，才能进行任何其他操作或提问。不得直接进入内容分析、询问风格或布局，只能先完成偏好设置。

使用Bash检查EXTEND.md的存在（优先级顺序）：

```bash
# 先检查项目级目录
test -f .baoyu-skills/baoyu-xhs-images/EXTEND.md && echo "project"

# 再检查用户级目录（跨平台：$HOME适用于macOS/Linux/WSL）
test -f "$HOME/.baoyu-skills/baoyu-xhs-images/EXTEND.md" && echo "user"
```

┌────────────────────────────────────────────────────┬───────────────────┐
│                        路径                        │     位置      │
├────────────────────────────────────────────────────┼───────────────────┤
│ .baoyu-skills/baoyu-xhs-images/EXTEND.md           │ 项目目录 │
├────────────────────────────────────────────────────┼───────────────────┤
│ $HOME/.baoyu-skills/baoyu-xhs-images/EXTEND.md     │ 用户主目录         │
└────────────────────────────────────────────────────┴───────────────────┘

┌───────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 检查结果   │                                              操作                                              │
├───────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 已找到     │ 读取、解析、显示摘要 → 进入步骤1                                                 │
├───────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ 未找到     │ ⛔ 阻塞项：仅运行首次设置（见下文） → 完成并保存EXTEND.md → 进入步骤1    │
└───────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────┘

**首次设置**（未找到EXTEND.md时）：

**语言**：使用用户输入语言或已保存的语言偏好。

通过一次调用AskUserQuestion完成所有问题。详细问题请参考`references/config/first-time-setup.md`。

**EXTEND.md支持**：水印 | 偏好风格/布局 | 自定义风格定义 | 语言偏好

Schema参考：`references/config/preferences-schema.md`

### 步骤1：内容分析 → `analysis.md`

读取源内容（如需保存则保存），并执行深度分析。

**操作步骤**:
1. **保存源内容**（如果不是文件形式）：
   - 用户提供文件路径：直接使用
   - 用户粘贴内容：保存到目标目录的`source.md`
   - **备份规则**：如果`source.md`已存在，重命名为`source-backup-YYYYMMDD-HHMMSS.md`
2. 读取源内容
3. **深度分析**（遵循`references/workflows/analysis-framework.md`）：
   - 内容类型分类（种草/干货/测评/教程/避坑...）
   - 钩子分析（爆款标题潜力）
   - 目标受众识别
   - 互动潜力（收藏/分享/评论）
   - 视觉机会挖掘
   - 滑动流设计
4. 检测源语言
5. 确定推荐图片数量（2-10张）
6. **生成待确认问题**（见步骤2）
7. **保存到`analysis.md`**

### 步骤2：确认1 - 内容理解 ⚠️

**目的**：验证理解程度+收集缺失信息。**不得跳过。**

**显示摘要**:
- 已识别的内容类型+主题
- 提取的核心要点
- 检测到的语气
- 源图片数量

**通过AskUserQuestion收集以下信息**:
1. 核心卖点（支持多选）
2. 目标受众
3. 风格偏好：真实分享 / 专业测评 / 美学氛围 / 自动选择
4. 额外上下文（可选）

**用户回复后**：更新`analysis.md` → 进入步骤3

### 步骤3：生成3种大纲+风格变体

基于分析结果+用户上下文，创建三种差异化的策略变体。每个变体包含**大纲结构**和**视觉风格推荐**。

**每种策略详情**:

| 策略 | 文件名 | 大纲 | 推荐风格 |
|----------|----------|---------|-------------------|
| A | `outline-strategy-a.md` | 故事驱动型：情感化、前后对比 | warm, cute, fresh |
| B | `outline-strategy-b.md` | 信息密集型：结构化、事实导向 | notion, minimal, chalkboard |
| C | `outline-strategy-c.md` | 视觉优先型：氛围感、文字极简 | bold, pop, retro |

**大纲格式**（YAML前置元数据+内容）:
```yaml
---
strategy: a  # a, b, 或 c
name: 故事驱动型
style: warm  # 本策略推荐风格
style_reason: "暖色调能增强情感叙事与个人连接"
elements:  # 来自风格预设，可在步骤4中自定义
  background: solid-pastel
  decorations: [clouds, stars-sparkles]
  emphasis: star-burst
  typography: highlight
layout: balanced  # 主布局
image_count: 5
---

## P1 封面
**类型**: 封面
**钩子**: "入冬后脸不干了🥹终于找到对的面霜"
**视觉**: 产品主图+温馨冬季氛围
**布局**: sparse

## P2 痛点
**类型**: 痛点
**信息**: 之前皮肤干燥的困扰
**视觉**: 前后对比场景
**布局**: balanced

...
```

**差异化要求**:
- 每种策略必须有不同的大纲结构和推荐风格
- 适配页面数量：A策略通常4-6页，B策略3-5页，C策略3-4页
- 包含`style_reason`字段，说明该风格适配策略的原因
- 参考步骤2中用户的风格偏好

参考模板：`references/workflows/outline-template.md`

### 步骤4：确认2 - 大纲&风格&元素选择 ⚠️

**目的**：用户选择大纲策略、确认视觉风格、自定义元素。**不得跳过。**

**展示每种策略**:
- 策略名称+页面数量+推荐风格
- 逐页摘要（P1 → P2 → P3...）

**通过AskUserQuestion提出三个问题**:

**问题1：大纲策略选择**
- 策略A（如果用户选择“真实分享”则推荐）
- 策略B（如果用户选择“专业测评”则推荐）
- 策略C（如果用户选择“美学氛围”则推荐）
- 组合：指定来自不同策略的页面

**问题2：视觉风格选择**
- 使用策略推荐风格（显示具体风格）
- 或从以下选项选择：cute / fresh / warm / bold / minimal / retro / pop / notion / chalkboard
- 或输入自定义风格描述

**问题3：视觉元素调整**（选择风格后展示）
展示所选风格的默认预设元素，然后询问：
- 使用风格默认设置（推荐）- 预览：背景、装饰、强调元素
- 调整背景 - 选项：solid-pastel / solid-saturated / gradient-linear / gradient-radial / paper-texture / grid
- 调整装饰 - 选项：hearts / stars-sparkles / flowers / clouds / leaves / confetti
- 输入自定义元素偏好

**用户回复后**:
- 单一策略 → 复制到`outline.md`并确认风格
- 组合策略 → 合并指定页面并确认风格
- 自定义需求 → 根据反馈重新生成
- 使用默认风格 → 直接采用预设的元素组合
- 调整背景 → 更新elements.background为用户选择
- 调整装饰 → 更新elements.decorations为用户选择
- 自定义元素 → 将用户偏好解析为elements字段
- 在`outline.md`的前置元数据中更新最终风格和元素

### 步骤5：生成图片

基于确认后的大纲+风格+布局：

**每张图片（封面+内容+结尾）的操作**:
1. 将提示词保存到`prompts/NN-{type}-[slug].md`（使用用户偏好语言）
   - **备份规则**：如果提示词文件已存在，重命名为`prompts/NN-{type}-[slug]-backup-YYYYMMDD-HHMMSS.md`
2. 使用确认后的风格和布局生成图片
   - **备份规则**：如果图片文件已存在，重命名为`NN-{type}-[slug]-backup-YYYYMMDD-HHMMSS.png`
3. 每生成一张图片后报告进度

**水印添加**（如果偏好设置中启用）:
在每张图片的生成提示词中添加：
```
添加一个微妙的水印“[内容]”，位置在[指定位置]。
水印需清晰可辨，但不得干扰主要内容。
```
参考文档：`references/config/watermark-guide.md`

**图片生成工具选择**:
- 检查可用的图片生成工具
- 如果有多个工具可用，询问用户偏好

**会话管理**:
如果图片生成工具支持`--sessionId`：
1. 生成唯一会话ID：`xhs-{topic-slug}-{timestamp}`
2. 所有图片使用同一个会话ID
3. 确保生成的图片视觉风格一致

### 步骤6：完成报告

```
小红书信息图系列制作完成！

主题: [主题]
策略: [A/B/C/组合]
风格: [风格名称]
布局: [布局名称或“多种布局”]
存储位置: [目录路径]
图片数量: 共N张

✓ analysis.md
✓ outline-strategy-a.md
✓ outline-strategy-b.md
✓ outline-strategy-c.md
✓ outline.md（已选：[策略]）

生成文件:
- 01-cover-[slug].png ✓ 封面（sparse布局）
- 02-content-[slug].png ✓ 内容页（balanced布局）
- 03-content-[slug].png ✓ 内容页（dense布局）
- 04-ending-[slug].png ✓ 结尾页（sparse布局）
```

## 图片修改规则

| 操作 | 步骤 |
|--------|-------|
| **编辑** | **先更新提示词文件** → 使用同一个会话ID重新生成 |
| **添加** | 指定位置 → 创建提示词 → 生成 → 后续文件重新编号（NN+1） → 更新大纲 |
| **删除** | 删除文件 → 后续文件重新编号（NN-1） → 更新大纲 |

**重要提示**：更新图片时，必须**先更新提示词文件（`prompts/NN-{type}-[slug].md`）**，再重新生成图片。确保修改可记录、可复现。

## 内容拆分原则

1. **封面（第1张图）**：钩子+视觉冲击力 → 使用`sparse`布局
2. **内容页（中间部分）**：每张图承载一个核心价值 → 使用`balanced`/`dense`/`list`/`comparison`/`flow`布局
3. **结尾页（最后1张图）**：行动号召/总结 → 使用`sparse`或`balanced`布局

**风格×布局适配矩阵**（✓✓ = 高度推荐，✓ = 适配性好）:

| | sparse | balanced | dense | list | comparison | flow | mindmap | quadrant |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| cute | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ |
| fresh | ✓✓ | ✓✓ | ✓ | ✓ | ✓ | ✓✓ | ✓ | ✓ |
| warm | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ |
| bold | ✓✓ | ✓ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ |
| minimal | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| retro | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ |
| pop | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |
| notion | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ |
| chalkboard | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓✓ | ✓ |
| study-notes | ✗ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ | ✓ |

## 参考文档

详细模板位于`references/`目录：

**元素**（视觉构建模块）:
- `elements/canvas.md` - 宽高比、安全区、网格布局
- `elements/image-effects.md` - 抠图、描边、滤镜
- `elements/typography.md` - 花字、标签、文字方向
- `elements/decorations.md` - 强调标记、背景、涂鸦、边框

**预设**（风格预设）:
- `presets/<name>.md` - 元素组合定义（cute、notion、warm等）

**工作流**（流程指南）:
- `workflows/analysis-framework.md` - 内容分析框架
- `workflows/outline-template.md` - 带布局指南的大纲模板
- `workflows/prompt-assembly.md` - 提示词组装指南

**配置**（设置项）:
- `config/preferences-schema.md` - EXTEND.md schema
- `config/first-time-setup.md` - 首次设置流程
- `config/watermark-guide.md` - 水印配置指南

## 注意事项

- 生成失败时自动重试1次 | 敏感人物使用卡通替代
- 使用用户确认的语言偏好 | 保持风格一致性
- **必须完成两次确认（步骤2和4）** - 不得跳过

## 扩展支持

通过EXTEND.md进行自定义配置。路径和支持选项请参考**步骤0**。