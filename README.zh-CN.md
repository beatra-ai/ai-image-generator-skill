# AI Image Generator Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Video Generator Skill](https://github.com/beatra-ai/ai-video-generator-skill)

生成、合成并编辑产品图、品牌视觉、海报、社交媒体配图、插画和照片的不同版本，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 生成、合成并编辑产品图、品牌视觉、海报、社交媒体配图、插画和照片的不同版本。 |
| **底层模型** | Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="先生成一张夏日阳光下的虚构鼠尾草绿陶瓷手冲咖啡套装照片，再把同一张图编辑成下雪的冬夜灯光场景，器具和摆放位置保持不变。由 Beatra AI 生成。"></p>

*先生成一张夏日阳光下的虚构鼠尾草绿陶瓷手冲咖啡套装照片，再把同一张图编辑成下雪的冬夜灯光场景，器具和摆放位置保持不变。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-image-generation-studio`](skills/ai-image-generation-studio) | [SKILL.md](skills/ai-image-generation-studio/SKILL.md) | 0.2.9 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-image-generation-studio) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `ai-image-generator`（安装名为 `ai-image-generation-studio`）。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-image-generator-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-image-generator-skill
claude plugin install ai-image-generation-studio@ai-image-generator-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-image-generator-skill
codex plugin add ai-image-generation-studio@ai-image-generator-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-image-generator-skill
copilot plugin install ai-image-generation-studio@ai-image-generator-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-image-generator-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ai-image-generator-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-image-generator-skill ai-image-generation-studio
```

也可以克隆本仓库，把 `skills/ai-image-generation-studio` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-image-generator-skill 安装 ai-image-generation-studio skill（目录 skills/ai-image-generation-studio），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 效果示例

<p align="center"><img src="assets/demo-2.webp" width="800" alt="把生成的手冲套装作为参考图，重新构图成一张亚麻桌布上的方形俯拍平铺图，搭配咖啡豆、滤纸和黄铜量勺。由 Beatra AI 生成。"></p>

*把生成的手冲套装作为参考图，重新构图成一张亚麻桌布上的方形俯拍平铺图，搭配咖啡豆、滤纸和黄铜量勺。由 Beatra AI 生成。*

在你的 Agent 里这样说：

```text
以 ./pourover-set.png 为产品参考，做一张社交媒体用的正方形俯拍平铺图：亚麻布上摆滤杯、分享壶、装着咖啡的杯子和糖罐，再撒几颗咖啡豆、放一张滤纸和一把黄铜量勺。器具的形状和釉色要能认出来。
```

提示词：

```text
New composition for a square social media post. Image 1 is the product reference: the sage-green ceramic pour-over dripper, the glass carafe, the sage-green mug and the speckled cream sugar bowl. Keep their shapes, glaze colors, speckled texture and proportions recognizable. Arrange them as a top-down overhead flat lay on a textured natural linen tablecloth: the dripper lying beside the carafe, the mug filled with black coffee seen from directly above, the sugar bowl, a small scattered line of whole coffee beans, a folded unbleached paper filter, and a brass coffee scoop. Soft even daylight from the upper left with gentle short shadows, calm balanced spacing between objects with breathing room around the edges, muted sage, cream, linen and warm brown palette, photoreal editorial product photography. No people, no hands, no text, no logos, no labels, no watermarks.
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 文本：文字描述 | — | — |
| **输入** | 图片：参考图或要修改的原图（可选） | JPG、PNG、WEBP | 单次最多 4 张 |
| **输出** | 图片：生成或修改后的图片 | PNG | 单次最多 4 张；1K、2K、4K |
| **输出** | 视频：以生成的图片为首帧的短视频（可选） | MP4 | — |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **文生图** — 11 个模型（Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
- **图生图** — 11 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图片编辑** — 8 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图生视频** — 11 个模型（Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime）；480p 至 4K；2–45 秒；画幅 16:9、1:1、21:9、3:4、4:3、9:16；MOV、MP4
  - 4K：Seedance 2.0，最长 15 秒
  - 45 秒：HappyWan、HappyWan Prime，最高 1080p
  - 原生音频：Wan 2.7、MiniMax H3

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 文生图 11；图生图 11；图片编辑 8；图生视频 11（Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 与同类方案对比

| | Beatra（本 skill） | [ZeroLu/Ultimate-AI-Media-Generator-Skill](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill) | [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | [black-forest-labs/skills](https://github.com/black-forest-labs/skills) |
| --- | --- | --- | --- | --- |
| 需要的账号或 key | 一个 Beatra 账号，不需要各家模型的 key | CyberBara API key，保存在 ~/.config/cyberbara/api_key（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/README.md#L68-L76)） | 自备 OPENAI_API_KEY（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/README.md#L338)） | BFL API key（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/README.md#L160-L166)） |
| 模型 | 文生图 11；图生图 11；图片编辑 8；图生视频 11（Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime） | CyberBara 图片模型：Nano Banana 2、Nano Banana 2 Lite、Nano Banana Pro、GPT Image 2、Midjourney v7、Seedream 5 Pro（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/README.md#L176-L181)） | OpenAI GPT Image 2、GPT Image 2.5 Flare 与 Sunburst（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/README.md#L154-L160)） | FLUX.2 与 FLUX.1 系列模型（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/README.md#L127-L137)） |
| 花钱前 | 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费 | 提交前可用 `quote` 命令查询 `estimated_credits` 和 `can_afford`（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/README.md#L105-L115)） | 换模型或增加出图数量前征得你同意；模型不明确时先确认；建议先出低画质草稿（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/README.md#L162-L164)） | 列出各模型价格，如 FLUX.2 [klein] 每张 $0.014 起、[pro] 每百万像素 $0.03 起；[dev] 非商用免费（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/README.md#L127-L135)） |
| 支持的 Agent | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw | OpenClaw、Claude Code、Codex、Claude Cowork、Cursor、Antigravity（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/README.md#L31-L36)） | Claude Code、Codex、OpenClaw、Hermes Agent（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/README.md#L39)） | 编程 Agent（skill 遵循 agentskills.io 规范）；另有 Claude Code 插件（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/README.md#L16-L68)） |
| 安装 | `npx skills add beatra-ai/ai-image-generator-skill` | `npx skills add ZeroLu/Ultimate-AI-Media-Generator-Skill --all`（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/README.md#L60)） | Claude Code 插件市场，或 Codex 的 skill 安装器（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/README.md#L219-L229)） | `npx skills add black-forest-labs/skills`（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/README.md#L29)） |
| 许可证 | MIT-0 | MIT（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/blob/f28e58f2b9814b2056417377c46f34fd35219702/LICENSE)） | MIT（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/blob/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f/LICENSE)） | MIT（[出处](https://github.com/black-forest-labs/skills/blob/8907d515b0ac270a988ec7a239add81ee13d6cba/LICENSE)） |
| 最近更新 | 随每次发布更新（v0.2.9） | 2026-09-08（[出处](https://github.com/ZeroLu/Ultimate-AI-Media-Generator-Skill/commit/f28e58f2b9814b2056417377c46f34fd35219702)） | 2026-09-30（[出处](https://github.com/wuyoscar/GPT-Image2-Skill/commit/9f8aa1a44a4a5c0f5a5d6e45eed564b3e2d5b87f)） | 2026-08-26（[出处](https://github.com/black-forest-labs/skills/commit/8907d515b0ac270a988ec7a239add81ee13d6cba)） |

事实核对于 2026-10-16。有误请到 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/issues) 提 issue。

## 你能得到什么

- **先明确方向，再开始生成** — 开始生成前先确定信息、主体、构图、风格、光线、配色、发布场景和必须保留的内容。
- **从真正重要的素材开始** — 使用文字描述、按顺序提供的一至四张参考图或一张原图，并沿用你选择的起点。
- **制作下一版前先看结果** — 检查生成的图像后，再选择一次局部修改、重新构图或重新生成。

## 适用场景

- **制作产品图** — 把已有产品放进新场景，或生成新的产品概念图，再检查外形、颜色、标签与发布场景。
- **制作广告与品牌视觉** — 围绕一条信息、一个配色方案和目标受众，制作广告图或品牌视觉草稿。
- **制作社交媒体配图与海报** — 根据发布渠道、横竖方向、文字要放的位置和想传达的信息，规划一张图。
- **创作插画与概念图** — 用明确的视觉风格探索插画、封面、场景或概念图。
- **修改照片或背景** — 以已有图像为原图，把修改重点放在指定的物体、区域、背景或整体效果上，并检查整张结果。
- **用参考图创作新图** — 按顺序使用产品、主体、风格或场景参考图来创作新图，再检查哪些特征被保留下来。

## 常见问题

### 这个工作室能做什么？

它可以从文字、参考图或已有原图出发，制作产品图、广告创意、品牌视觉、海报、社交媒体配图、插画、概念图、照片的不同版本和背景修改。

### 可以使用我自己的照片或产品图吗？

可以。一至四张已有图像可以按顺序引导新构图，也可以让第一张图作为需要修改的原图。

### 可以只修改图片的一部分吗？

可以。局部修改只改已有原图中的指定区域。

### 它使用哪些图像模型？

它会根据图像目标、参考素材、画幅、出图数量和创作设置匹配当前模型，并在指名模型适合这些输入时沿用该选择。

### 系列图片怎么保持统一？

系列里的每张图都沿用同一方向、文字描述、参考图、主体特征、风格、标识位置和文字计划。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update ai-image-generation-studio` 或 `gh skill update ai-image-generation-studio`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/ai-image-generation-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-image-generator-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
