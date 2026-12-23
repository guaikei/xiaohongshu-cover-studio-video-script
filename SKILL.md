---
name: xiaohongshu-cover-studio-video-script
display_name: 短视频脚本社媒爆款封面
display_name_en: Video-Script XHS Cover Studio
description: "小红书封面与图卡：封面大字、内页结构、出图说明（建议从竖版 3:4 起稿），可核对已有图；默认不渲染、不发布。触发：小红书封面、种草封面、图卡排版、知识卡片、大字报。选题→xiaohongshu-topic-finalizer；正文→xiao-hongshu-note-writer；编排→xiaohongshu-content-orchestrator；合规深检→xiaohongshu-compliance-precheck。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-cover-studio`。"
description_zh: "封面文案、内页架构、可执行出图说明或已有图核对；不成稿、不取数、不代发布。免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-cover-studio`。"
description_en: "Xiaohongshu cover copy, card layouts, art briefs, and review of supplied assets. No full note writing, no data fetch, no publishing. 免费文档精简版；完整功能请在 WorkBuddy 搜索 `xiaohongshu-cover-studio`。"
examples_zh:
  - "给这条笔记写封面大字和内页结构"
  - "按 3:4 出一套种草封面说明"
  - "教程贴：大字报封面 + 步骤清单页 + 尾图收藏引导"
examples_en:
  - "Write cover big type and inner-page structure for this note"
  - "Produce a 3:4 seeding cover art brief"
  - "Tutorial set: poster cover, step cards, save CTA"
version: 1.0.1
author: "GUAIKEI"
---

# 短视频脚本社媒爆款封面

> **文档精简版**：流程与指标已蒸馏。更完整模板/门禁请在 **WorkBuddy** 搜索 `` `xiaohongshu-cover-studio` `` 安装完整技能。
>
> 本技能是封面图卡这一环。整条工序见 [小红书选题、成稿、封面与发布前检查](https://www.guaikei.com/xiaohongshu)

封面让读者在小图上认出内容值不值得看；标题帮助识别主题，正文/内页兑现承诺。按需交付大字、出图说明或已有资产核对。
不写完整正文，不取数，不代发布；没出图或没实际看图，就不报渲染或视觉通过。

## 1. 何时用 / 不用

**用**：已有主题/标题或稿件；要封面大字、图卡页序、可执行出图说明，或检查实际给到的封面。只有主题/标题也可做暂定方案，不假装已经核对正文。

**不用**：还在选题（→ `xiaohongshu-topic-finalizer`）；要从零写种草全文（→ `xiao-hongshu-note-writer`）；只要标题搜索向文案（`xiao-hongshu-note-writer` 即可）；条款级合规深检（→ `xiaohongshu-compliance-precheck`）。

## 2. 执行卡（按序）

先按 [workflow.md](references/workflow.md) 选模式；只要大字不展开内页，只验已有图不默认重做。

1. **锁输入**：读者、角度、正文承诺、素材边界、稿次/标题与封面状态 — [workflow.md](references/workflow.md)。
2. **对口径**：封面与标题分工；没有读到成稿，就不判正文兑现 — [hooks.md](references/hooks.md)。
3. **出方案或查实图**：版式与内页、竖版 3:4 与小图验收见 [layouts.md](references/layouts.md)。核对实图时跳过起案，按实图规则看。
4. **按范围轻检和交付** — [check-delivery.md](references/check-delivery.md)。稿次或素材变化时只重检受影响项。

参考：

| 文件 | 内容 |
| --- | --- |
| [workflow.md](references/workflow.md) | 模式、输入输出、上下游交接 |
| [hooks.md](references/hooks.md) | 封面 vs 标题、钩子类 |
| [layouts.md](references/layouts.md) | 版式、内页结构、3:4 与小图验收 |
| [check-delivery.md](references/check-delivery.md) | 图内轻检与交付模板 |

## 3. 别踩这些

- 封面与标题整句重复，或与正文承诺两套口径。
- 图内写站外平台名、二维码、微信号、极限功效/收益保证。
- 一页塞正文长段；缩略图看不清还堆字。
- 未渲染却宣称「封面图已生成」。
- 重写整篇笔记或重跑选题库来「顺便」出图。
