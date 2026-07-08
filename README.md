# 从关键词到小红书内容包 Skill

这是一个给小红书 / RedNote 创作者用的开源轻量 Skill：当你只有一个关键词、主题、截图、链接或灵感素材时，它帮你先跑出一版可发布的内容包，而不是停在“给你一些建议”。

很多创作者真正卡住的地方不是没有灵感，而是灵感到发布中间断掉了：

- 有关键词，但不知道选哪个角度。
- 有截图或链接，但不知道怎么变成自己的内容。
- 标题、封面、正文、关键词各写各的，最后不成一条完整笔记。
- 想做小红书图文，但不知道每一页应该承担什么任务。

这个 Skill 把中间流程补齐：从关键词/灵感出发，生成角度、标题、封面文案、图文页结构、正文、10 个发布关键词、置顶内容和发布后复盘提醒。

## 你下载后可以用它做什么

- 把一个关键词变成一版小红书内容包。
- 从截图、链接、参考图、保存笔记中提炼适合自己的选题角度。
- 生成 3 个带关键词锚点的标题。
- 写出封面主标题和视觉方向。
- 默认生成 4 页图文结构，也可以扩展到 7 页。
- 生成正文区文案、10 个发布关键词、置顶评论或置顶内容。
- 补一个发布前检查点和 24 小时复盘点。

## 适合谁

- 有灵感，但不知道怎么变成一篇小红书的人。
- 想从关键词、截图、参考内容出发快速做一版图文的人。
- 想让 Agent 帮自己跑完整内容流程，而不是只给标题的人。
- 做知识类、AI 工具、职场、成长、本地生活、产品种草内容的人。
- 给客户做小红书内容初稿，希望输出格式稳定的人。

## 为什么这个 Skill 值得单独装

普通内容生成很容易直接给你一堆标题或一段正文。问题是，小红书不是只有正文。

一条可发布内容至少要对齐：

1. 主题角度。
2. 标题点击理由。
3. 封面第一眼信息。
4. 每一页图文的任务。
5. 正文区补充说明。
6. 发布关键词。
7. 评论区或置顶内容。
8. 发布后看什么数据。

这个 Skill 会把这些放进同一个内容包里，让你拿到后可以继续精修，而不是重新拼装。

## 3 分钟上手

把这个仓库里的 `SKILL.md` 放到你的 Agent Skill 目录，然后这样问：

```text
用 xhs-keyword-to-content-package 帮我做一版小红书内容包。
关键词：AI 内容流程
目标读者：想稳定更新的 solo 创作者
形式：4 页图文
核心观点：工具不是问题，缺的是从选题到复盘的流程
目标：收藏和关注
```

## 你会拿到什么结果

默认输出会包括：

- 素材读取或假设说明。
- 1 个推荐选题角度和 1 个备用角度。
- 3 个标题。
- 封面文案和视觉方向。
- 4-7 页图文内容。
- 正文区文案。
- 10 个发布关键词。
- 置顶评论或置顶内容建议。
- 发布前检查和 24 小时复盘提醒。

## 公开版边界

这个开源版只基于你提供的关键词、截图、链接说明或可见素材来生成第一版内容包。它不自动发布，不登录平台，不承诺数据结果，也不会复制别人的内容。

## Search Keywords

English keywords:

`Xiaohongshu content workflow`, `RedNote content package`, `keyword to content`, `social media content package`, `graphic note workflow`, `creator content workflow`, `XHS content strategy`, `AI skill for creators`.

中文关键词：

`从关键词到内容`, `小红书内容包`, `小红书图文流程`, `灵感素材到选题到稿子`, `一条龙出内容`, `小红书正文`, `小红书发布文案`, `创作者工作流`.

## Why This Exists


A keyword alone is not a publishable post. Creators need angle selection, title, cover, page structure, caption, keywords, and a review loop.
This Skill creates a minimum usable content package first, then marks assumptions and next improvements.

## What It Can Do

- source reading or assumptions
- one recommended angle and one backup angle
- 3 titles with keyword anchors
- cover copy and visual direction
- 4-7 graphic-note pages or script/storyboard
- caption/body copy
- 10 publishing keywords
- pinned comment or pinned-note idea
- pre-publish check and 24h review instruction

## Best Inputs

- keyword, topic, link, screenshot, reference image, or saved note
- account direction and target audience
- desired format: graphic note, spoken video, Vlog, or mixed
- must-include points
- platform goal: saves, comments, follows, leads, or sales

## Workflow

- Clarify audience and content goal when needed.
- Read the visible inspiration material and mark assumptions.
- Generate topic angles and pick the best one.
- Create the minimum publishable package.
- Check title, cover, pages, caption, and keywords for consistency.
- End with pre-publish and post-publish review actions.

## Output Contract

Default output:

1. Scope and assumptions
2. Input reading
3. Main judgment
4. Structured table or checklist
5. Recommended next action
6. Boundary notes

For detailed rules, see `references/workflow-rules.md`.

## Example Prompt

```text
Use $xhs-keyword-to-content-package for this task:
Keyword: AI 内容流程
Audience: solo creators
Goal: saves and follows
Format: 4-page graphic note
Visible idea: collecting tools is not enough; creators need a repeatable workflow
```

## Example Output Shape

See `examples/sample-output.md` for a short sample.

## Open-Source Boundary

This standalone open version includes:

- reusable creator workflow instructions
- input and output contracts
- workflow rules
- example output
- Agent metadata
- MIT license

This standalone open version does not include:

- private platform credentials
- automatic publishing
- private analytics connectors
- scraping or monitoring
- guaranteed traffic, growth, sales, or viral outcomes
- copying another creator's content
- internal operating notes or private project context

## Repository Map

- `SKILL.md`: Agent entrypoint and workflow rules
- `agents/openai.yaml`: Agent display metadata
- `references/workflow-rules.md`: detailed workflow and quality rules
- `examples/sample-output.md`: sample input and output shape
- `LICENSE`: MIT license

## Recommended GitHub Description

> Open Skill for turning a Xiaohongshu / RedNote keyword, topic, screenshot, link, or inspiration note into a publishable content package with angle, titles, cover copy, pages or script, caption, keywords, and review loop.

## Suggested GitHub Topics

`content-package`, `xiaohongshu`, `rednote`, `creator-tools`, `content-workflow`, `social-media`, `graphic-note`, `ai-skill`, `open-source`

## License

MIT
