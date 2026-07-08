# XHS Keyword To Content Package Skill

Open Skill for turning a Xiaohongshu / RedNote keyword, topic, screenshot, link, or inspiration note into a publishable content package with angle, titles, cover copy, pages or script, caption, keywords, and review loop.

中文一句话：从一个关键词、主题、截图、链接或灵感素材，生成一版可发布的小红书 / RedNote 内容包。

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
