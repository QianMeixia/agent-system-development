# Agent System Development

[English](README.md) · **简体中文** · [安装](#安装) · [看案例](#看案例) · [指南](#指南)

**Agent 说“已完成”，用户却什么都没收到。结果丢在哪一步？**

把一次失败记录交给 Codex。这个 Skill 帮你找出最早能确认的偏差，设计一次能区分不同原因的检查，再把修复办法变成下次能复用的回归测试。

## 先试一题，不用安装

同一个项目里，系统报了 **28 次“没有计划”**。你会先改提示词、让 Agent 重交，还是去查读取逻辑？把下面这段简化记录复制给 Codex 就能试，不用提供自己的代码。

```text
请阅读 https://github.com/QianMeixia/agent-system-development/blob/main/agent-system-development/SKILL.md
按其中的诊断方法分析以下样例，只用给出的信息，不改文件。
提交计划 P7，省略附件 → accepted
查询计划 P7 → no_plan
附件是选填项。凭这两条记录，能确认什么？
只做一次检查，怎么区分索引错误和查询错误？
修完以后，应该测哪些情况？
```

<details>
<summary><strong>展开看真实原因，对照你的诊断</strong></summary>

“已接收”只说明提交端返回了成功。沿着同一个计划 ID 查 P7 的存储记录和索引。如果记录在、索引不在，先查建索引的条件。如果两者都在，再查读取端的过滤条件。

**这次真正出错的是两处规则。** 提交端已经允许省略附件，索引端却还把附件当成必填项。让 Agent 原样重交多少次，都会撞上同一条规则。

两处统一为选填后，再从用户入口分别查回带附件和不带附件的计划。最后故意漏掉真正的必填项，确认系统仍会拒绝。

</details>

[**安装 Skill**](#安装)，就能对自己的代码做同样的排查。如果 Codex 无法打开网页，安装后把示例第一行换成 `$agent-system-development` 即可。

## 看案例

**54 秒看三个坑** · 为了通过检查，Agent 把引用里的 81 个行号删了。这样的“通过”该怎么查？

https://github.com/user-attachments/assets/7fd98fe0-bb00-4a06-99db-4033af6cfeb8

<details>
<summary>展开观看完整的 11 个案例 · 3:15</summary>

https://github.com/user-attachments/assets/d1e5886f-e1fd-499a-a566-6e71d491caaa

</details>

## 换成你的项目

在项目目录打开 Codex，附上一段脱敏日志，或者让它直接从代码入手。

```text
$agent-system-development
请沿着本项目里一次工具调用，从返回成功追到用户真正收到结果的地方。
指出最早可能丢失结果的位置，标出文件和函数，区分已证实和待验证的判断。
给出一个能复现问题的最小测试。先不改代码。
```

这套方法来自一个项目开发过程中积累的 **9 类、148 条经验**。下面是另外三个值得试的问题。

| 你遇到的情况 | 可以直接问 Codex |
| --- | --- |
| 准备搭多 Agent 系统 | 用一个真实任务走一遍。哪些判断需要模型，哪些步骤用代码就能做？ |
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
