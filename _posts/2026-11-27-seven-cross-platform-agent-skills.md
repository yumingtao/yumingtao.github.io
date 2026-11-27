---
layout: post
title: 我做了 7 个跨平台的 agent skills
---

过去几个月，我把日常开发里反复用到的一些行为规则，收进了一个叫 [agent-skills](https://github.com/yumingtao/agent-skills) 的仓库。现在里面有 7 个完整的 skill，每个都能独立使用，装在一起又能串成一条工程环。

它们有几个共同特点：**零运行时依赖、零网络调用、零构建步骤** —— 本质就是提示词资产，把文件夹丢给 agent 就能用。而且是平台中立的：Claude Code、Codex、Cursor、OpenCode、Windsurf、Gemini、GitHub Copilot、CodeBuddy、Hermes 都能跑。

## 这 7 个 skill 分别做什么

| Skill | 解决什么问题 |
|---|---|
| **[diagram-generator](https://github.com/yumingtao/agent-skills/tree/main/skills/diagram-generator)** | 把一句架构简报或代码库笔记，生成独立的 HTML/SVG 技术图 —— 系统图、基础设施图、信任边界图、数据流转图、部署图、流程图 |
| **[clarify-before-acting](https://github.com/yumingtao/agent-skills/tree/main/skills/clarify-before-acting)** | 面对模糊请求时先问清楚再动手：自己调研、复用记忆里的答案、按队列逐个澄清，方向上绝不靠猜 |
| **[insight-challenge](https://github.com/yumingtao/agent-skills/tree/main/skills/insight-challenge)** | 对代码审查的发现做对抗式验证 —— 用锚定到源码的反证逐条质询，输出 overturned / weakened / confirmed，而不是照单全收 |
| **[defect-detective](https://github.com/yumingtao/agent-skills/tree/main/skills/defect-detective)** | 修 bug 之前先只读分诊：这是已知问题吗、该归哪个团队、最近改了什么，最后给一份可直接复制的建票建议 |
| **[session-retrospective](https://github.com/yumingtao/agent-skills/tree/main/skills/session-retrospective)** | 会话结束时把系统性失误写成可聚合的 JSONL 信号 —— 同一问题复发就是规则缺口，优先级自动升级，然后逐项闭环修复 |
| **[workflow-skill-designer](https://github.com/yumingtao/agent-skills/tree/main/skills/workflow-skill-designer)** | 设计 orchestrator + phases 结构化 workflow skill 的元技能：薄协调器 + 渐进加载的阶段文件 |
| **[skill-maintainer](https://github.com/yumingtao/agent-skills/tree/main/skills/skill-maintainer)** | 维护已有的 skill：一次只提案一条缺口，确认后才写入，避免一次改太多引入漂移 |

## 它们可以串起来

单独装一个就能解决自己的问题。装在一起时，它们落在同一条工程环上：

```
clarify-before-acting（方向闸门）
  → diagram-generator / insight-challenge / defect-detective（执行站）
  → session-retrospective（收口，记录系统性失误）
  → skill-maintainer / workflow-skill-designer（把复发的缺口固化成新规则）
```

三条可以直接照做的组合：

- **修一个 bug**：方向不清先走 `clarify-before-acting`，然后 `defect-detective` 分诊，会话结束用 `session-retrospective` 收口。
- **核对一条审查发现**：`insight-challenge` 出裁决，误判在会话结束时记入 `session-retrospective`。
- **把重复流程做成 skill**：`session-retrospective` 里反复出现的缺口，交给 `workflow-skill-designer`。

## 怎么安装

每个 skill 独立可用 —— 只复制或软链你需要的那个文件夹就行。

### 方式一：从各市场一键安装

- **SkillHub**（国内）：`skillhub install yumingtao-diagram-generator --namespace user_95900c57`，全部 7 个见 [我的 SkillHub 主页](https://skillhub.cn/user/user_95900c57)
- **ClawHub**（全球）：`clawhub install yumingtao/diagram-generator`，全部见 [clawhub.ai/@yumingtao](https://clawhub.ai/@yumingtao)
- **skills.sh**：`npx skills add yumingtao/agent-skills`（一次性装可发现的 7 个）
- **DSH**（DeepSeek Harness）：`dsh plugin --profile web add yumingtao-diagram-generator`

### 方式二：从 GitHub 软链（所有 agent 通用）

```bash
ln -s /absolute/path/agent-skills/skills/diagram-generator ~/.claude/skills/diagram-generator
```

Codex 换成 `~/.codex/skills/`，其他平台同理。

## 最后

这些 skill 都在 [yumingtao/agent-skills](https://github.com/yumingtao/agent-skills) 开源（MIT）。如果你觉得某个对你有用，欢迎 **给仓库点个 ⭐ star**，也欢迎提 issue 告诉我哪里不好用 —— 反馈会直接进 `session-retrospective` 的缺口队列，变成下一次改进。
