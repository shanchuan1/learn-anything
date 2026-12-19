# learn-anything

**知识地图 + 可视化 + 费曼闭环** —— 一个给 AI 编码助手用的学习 skill。

看懂 ≠ 学会。多数「知识地图」只解决前一半：把领域画出来。本 skill 在地图之后补上闭环：费曼复述检验、实操任务、间隔复习，学完能讲、能做、记得住。

> Turn anything you want to learn into a knowledge map, an interactive visualization, and a Feynman-style mastery loop. A skill for AI coding agents (Claude Code, Codex, and compatible runtimes).

## 六层流程

1. **全局地图** — 领域由哪几块组成、上下游与边界，一张图说清
2. **知识清单** — 每项标三档：必须自己掌握 / 可用现成服务代替 / 现阶段可以不学，并明说砍掉了什么
3. **关联机制** — 概念间怎么互相作用，一个完整流程走一遍；只列名词不讲机制 = 不合格
4. **行动路径** — 按依赖排序，每步给预计时长和「学完能做什么」，映射到你的目标
5. **费曼检验** — 口头复述题 + 面试式追问，只问机制不背定义，答对才算过
6. **实操 + 间隔复习** — 每块一个能在真实环境跑的最小任务；1 / 3 / 7 / 21 天回忆题

## 安装

**Claude Code**

```bash
git clone https://github.com/shanchuan1/learn-anything.git ~/.claude/skills/learn-anything
```

**Codex**

```bash
git clone https://github.com/shanchuan1/learn-anything.git ~/.agents/skills/learn-anything
```

装好后新开会话，说「知识地图：MCP 协议」「我想学 X」或「帮我搞懂 X」即可触发；也可以显式点名 `$learn-anything`（Codex）。

## 个性化

编辑 `references/learner-profile.md`：写下你的背景、目标和讲解语域偏好。skill 每次开始会先读它——熟悉领域用专业术语 + 你已有经验做类比，陌生领域切小白完整版。

## 结构

```
SKILL.md                        # 六层流程与规则
references/learner-profile.md   # 学习者画像（改成你自己的）
templates/knowledge-map.md      # 每次输出的骨架
templates/review-log.md         # 1/3/7/21 天复习追踪表
examples/                       # 示例输出
```

## License

MIT
