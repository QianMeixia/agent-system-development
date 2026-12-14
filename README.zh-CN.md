# Agent System Development

[English](README.md) · **简体中文** · [试一试](#试一试) · [安装](#安装) · [看案例](#看案例) · [指南](#指南)

## 专为设计复杂 Agent 系统打造的 Codex Skill

设计一个多 Agent 系统，先问两个问题。**哪些步骤根本不需要 Agent？下一位 Agent 真正需要读什么？**

- **能用代码可靠完成的工作，直接交给代码。** 解析、按 ID 去重、计数、写文件都不经过模型。让 Agent 判断两条描述不同的反馈是否指向同一个问题。
- **Agent 之间只传摘要和指引。** 原始数据、完整分析和证据写入文件。下一位 Agent 根据指引，按需读取影响决策的那几条记录。

## 试一试

假设你要从一万条用户反馈中选出下个版本最值得修的三个问题。现在，三个 Agent 都在读同一份长文件，连统计结果也要重新抄一遍。

把下面这段发给能访问 GitHub 的 Codex，无需安装，也无需准备数据。

```text
请阅读 https://github.com/QianMeixia/agent-system-development/blob/main/agent-system-development/SKILL.md
用这个 Skill 重新设计下面的多 Agent 系统，只给方案，不改文件。

A 逐条读取一万条反馈，按 ID 去重、计数，把全部原文发给 B。
B 按语义归类，把完整分析和原文一起发给 C。
C 重新计数，选出下个版本优先修复的三个问题。

哪些步骤可以直接交给代码？哪些判断还需要 Agent？
让 Agent 之间只交付摘要和指引，大量信息落文件。
请画出新的数据流，给一条实际交接消息，并说明接收方如何核实证据。
```

<details>
<summary><strong>展开对照一种设计，看看 A 还需要存在吗？</strong></summary>

| 谁来做 | 做什么 | 结果放在哪里 |
| --- | --- | --- |
| 导入程序 | 解析数据，按反馈 ID 去重，保留原文 | `feedback.jsonl` |
| 分析 Agent | 分批判断哪些反馈描述了同一个问题，标出有歧义的记录 | `groups.jsonl`，记录问题编号、反馈 ID 和判断依据 |
| 统计程序 | 按问题编号统计不同反馈 ID 的数量，生成证据索引 | `counts.csv` 和 `evidence/问题编号.jsonl` |
| 决策 Agent | 根据影响程度、出现频率和反例决定优先级 | `priorities.md` |

A 原来的工作全部由导入程序完成，可以移除这个角色。B 和 C 之间只需传这样一条消息。

> **摘要**　F17 组可能混入了两种问题。部分用户被重复扣款，另一些用户只收到了两条通知。合并统计会高估实际扣款的影响。  
> **指引**　先看 `evidence/F17.jsonl` 中的 R42 和 R87，核对反馈里提到的是两笔扣款，还是两条通知。证据不足时标为待核实，暂缓确定优先级。

这里的编号仅用于示例。接收方需要能打开同一批次的文件。如果文件不可读，就明确指出缺少什么，保留未核实状态。

</details>

如果 Codex 无法访问网页，先[安装 Skill](#安装)，再把示例第一行换成 `$agent-system-development`。

## 用在你的项目里

```text
$agent-system-development
选本项目里一条真实的多 Agent 调用链，画出改造前后的数据流。
找出可以由代码直接完成的步骤，以及在 Agent 之间反复传递的大段内容。
标出相关文件和函数，给出精简后的交接消息、文件位置和按需读取条件。
说明如何用同一批任务比较模型调用次数、总成本和结果质量。先不改代码。
```

## 看案例

**54 秒看三个坑** · 为了通过检查，Agent 把引用里的 81 个行号删了。这样的“通过”该怎么查？

https://github.com/user-attachments/assets/7fd98fe0-bb00-4a06-99db-4033af6cfeb8

<details>
<summary>展开观看完整的 11 个案例 · 3:15</summary>

https://github.com/user-attachments/assets/d1e5886f-e1fd-499a-a566-6e71d491caaa

</details>

这套方法来自一个项目开发过程中积累的 **9 类、148 条经验**。下面是另外三个值得试的问题。

| 你遇到的情况 | 可以直接问 Codex |
| --- | --- |
| 工具超时了 | 重试前，怎样确认上一次操作有没有生效？ |
| 14 位负责人都派了活，却没人追问 | 哪个尚未核实的结论足以改变最终答案？谁拿到了核实它所需的材料？ |
| 平均输入字符数降了 43.8% | 把重试和额外轮次算进去，每个成功任务的成本降了吗？质量有没有变？ |

## 安装

下载或克隆本仓库，在仓库根目录运行以下命令。适用于 macOS 和 Linux，已有同名目录时会保留原安装。

```sh
dest="$HOME/.agents/skills/agent-system-development"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  printf '已存在  %s\n' "$dest"
else
  mkdir -p "$HOME/.agents/skills" && cp -R ./agent-system-development "$dest"
fi
```

仅在某个项目使用时，将整个 [技能目录](agent-system-development/) 复制到该项目的 `.agents/skills/` 下即可。新开 Codex 会话，输入 `$agent-system-development` 调用。技能正文和指南为简体中文，也可以要求用英文回答。

[Codex 技能官方文档](https://developers.openai.com/codex/skills/)

## 指南

[技能入口](agent-system-development/SKILL.md)

| 指南 | 排查重点 |
| --- | --- |
| [设计与信息流](agent-system-development/references/design-and-context.md) | 模型实际收到了什么？ |
| [模型行为与协作](agent-system-development/references/agent-behavior.md) | 当时是否还有必要、可行的下一步？ |
| [工具与运行语义](agent-system-development/references/tools-and-runtime.md) | 哪些动作已执行、已交付或可以重试？ |
| [宿主与配置](agent-system-development/references/host-and-configuration.md) | 本次请求实际采用了哪些设置？ |
| [开发与验证隔离](agent-system-development/references/development.md) | 测试实际加载的是哪一版代码？ |
| [效果验证](agent-system-development/references/evaluation.md) | 改动是否改善了用户最关心的结果？ |
