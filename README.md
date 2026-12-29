# Research Skills

两套中文科研 Skill，分别用于选题和写调研报告。可以单独使用，也可以先筛选题目，再把同一批证据写成组会稿。

| 你手里有什么 | 用哪个 Skill | 会得到什么 |
| --- | --- | --- |
| 几个想法、论文和可用数据 | [科研选题与预实验](skills/choose-research-topic/SKILL.md) | 推荐顺序、与相近工作的差别、成本最低的关键对照，以及什么结果会让你换题 |
| 调研笔记、旧稿和实验记录 | [科研调研报告](skills/write-research-brief/SKILL.md) | 一份中文报告，先写推荐理由，再分开列出已做实验、数据核查和下一步计划 |

## 在 Codex 中使用

克隆仓库并在 Codex 中打开仓库根目录。[AGENTS.md](AGENTS.md) 会引导 Codex 读取对应的说明。要在其他项目复用，也可以把 [skills](skills) 下需要的技能文件夹完整复制到目标项目的 `.agents/skills/` 目录，保留其中的示例和配置。

```sh
git clone https://github.com/justinleo624/research-skills.git
cd research-skills
```

## 可以直接这样问

**选题**

> 用 $choose-research-topic 比较这三个题。我们有一学期的匿名作答记录，只有一周能做预实验。先试哪一个？最简单的规则能做到什么程度？什么结果会让你放弃它？

**写报告**

> 用 $write-research-brief 把这些笔记、旧稿和结果表合成一页组会稿。按推荐程度列出全部候选，单列我们跑过的实验。只有脚本的项目放到计划里。

## 看看具体怎么做

- [怎样把一个方向缩成能验证的问题](skills/choose-research-topic/references/decision-cases.md)
- [怎样把空泛的调研稿改成能讨论的报告](skills/write-research-brief/references/rewrite-examples.md)

示例为虚构的教学材料。实际使用时，请提供自己的论文来源、样本说明和实验记录。
