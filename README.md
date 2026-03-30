# nuomi-reading-card

一个 Claude Code Skill，帮你把一篇文章变成一张带主题插画的读书行动卡片。

## 它做什么

1. 你给它一个文章 URL（或粘贴正文、PDF、txt、Word 文件）
2. 它读取文章内容，判断文章类型（方法论 / 故事 / 观点 / 新闻）
3. 根据类型选择追问路径，问你 3 个问题，每次只问一个
4. 从你的回答中（不是文章中）提炼核心收获和下一步行动
5. 生成一张带主题插画的图片卡片

## 安装方法

### 方式一：克隆安装

```bash
# 克隆仓库
git clone https://github.com/Ethan-Tang-2035/nuomi-reading-card.git

# 复制到 Claude Code skills 目录
cp -r nuomi-reading-card/ ~/.claude/skills/
```

### 方式二：手动安装

1. 下载 `SKILL.md` 文件
2. 放到 `~/.claude/skills/nuomi-reading-card/` 目录下
3. 重启 Claude Code

## 使用方法

在 Claude Code 中输入：

```
/nuomi-reading-card https://example.com/article
```

或者说：

- "帮我拆这篇文章 https://..."
- "做个读书卡片"
- "把这篇文章变成卡片"

## 支持的输入方式

| 输入方式 | 说明 |
|---------|------|
| URL 链接 | 通过 web reader 抓取文章全文 |
| 直接粘贴 | 把文章正文粘贴到对话中 |
| PDF 文件 | 给出 PDF 文件路径 |
| 纯文本文件 | 给出 .txt 文件路径 |
| Word 文件 | 给出 .docx 文件路径 |

## 设计理念

这个 Skill 参考了 gstack Office Hours 的 5 个核心设计原则：

1. **角色绑定** — 不是"阅读助手"，而是"阅读教练"。助手帮你做事，教练帮你思考。
2. **HARD GATE** — 禁止全文摘要、思维导图、金句等无用输出。追问链没走完，不会出卡片。
3. **智能路由** — 根据文章类型选择不同的追问路径，不是万能总结器。
4. **反谄媚** — 敷衍的回答会被指出，不会顺着你说"挺好的"。
5. **有交付物** — 追问结束后输出可保存、可分享的图片卡片。

## 文章类型与追问路径

| 文章类型 | 判断关键词 | 追问方向 | 卡片风格 |
|---------|-----------|---------|---------|
| 方法论/教程 | "如何"、"步骤"、"方法"、"教程" | 目的 → 认知冲突 → 行动 | bridge + bold-graphic |
| 故事/案例 | "故事"、"案例"、"经历"、"创业" | 共鸣 → 教训 → 迁移 | story-mountain + storybook-watercolor |
| 观点/评论 | "认为"、"应该"、"观点"、"批评" | 立场 → 反驳 → 行为改变 | binary-comparison + chalkboard |
| 新闻/资讯 | "发布"、"融资"、"数据"、"报告" | 信号 → 影响 → 应对 | hub-spoke + corporate-memphis |

## 依赖

- [baoyu-infographic](https://github.com/baoyuio/baoyu-infographic) — 生成带插画的图片卡片
- web reader MCP tool — 抓取文章内容

## License

MIT
