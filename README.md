# Agent System Development

**English** · [简体中文](README.zh-CN.md) · [Install](#install) · [Guides](#guides)

**A Codex skill for designing, debugging, and evaluating single-agent and multi-agent systems.**

**Your agent submitted a plan. The system reported it missing 28 times. Where would you look first?**

In this incident, the writer allowed an optional field to be omitted. The indexer still required it. The fix was to align the two rules and test whether a plan without that field survived the trip from submission to retrieval.

`$agent-system-development` helps you trace a failure like this from the user's goal to the first observable mismatch. It draws on **148 lessons across nine areas** of one project's development history, organized into **six guides** that Codex reads as needed.

**Watch the trailer · 0:52**

https://github.com/user-attachments/assets/c30e2c9b-5991-4f5d-9b56-0990a8349cd0

<details>
<summary>Watch all 11 cases · 3:20</summary>

https://github.com/user-attachments/assets/a6c84a5e-85f7-44da-88c9-1a577f901a26

</details>

## Try it on a failing run

Paste this example into Codex after installing the skill. For your own run, include a redacted input, tool results and the final output.

```text
$agent-system-development
Reply in English. Diagnose this run without editing files.

Expected: A submitted plan remains visible without optional attachments.
Observed: Submission succeeded. The next lookup returned no_plan.

What is the first confirmed mismatch? What is still a hypothesis?
How would you distinguish an indexing error from a lookup error?
Suggest a minimal fix and a regression test with and without attachments.
```

**What a useful diagnosis should tell you**

- **What the trace proves.** Submission succeeded and lookup failed. Those two observations alone cannot tell you which component lost the plan.
- **What to inspect next.** Follow the same plan ID through storage, index creation and retrieval. If the index entry exists, check the reader's filters before changing the writer.
- **How to verify a fix.** Submit two otherwise identical plans, one with attachments and one without. Retrieve both through the normal user-facing path. Check that a genuinely invalid plan still fails validation.

## What else can you ask?

| Task | A useful question |
| --- | --- |
| Design an agent | Which decisions need a model? Which facts can code supply directly? What should the user receive if a tool times out? |
| Review a multi-agent workflow | All 14 leads delegated work, yet none resumed a thread. Which open questions could change the answer, and did anyone verify them independently? |
| Debug recovery | A request timed out. How can we tell whether it took effect before deciding to retry? |
| Evaluate a change | Average input length fell 43.8%. Did total cost or answer quality improve on the same tasks? |

## Install

Download or clone this repository. From its root, run the following in a macOS or Linux shell. The command leaves an existing installation untouched.

```sh
dest="$HOME/.agents/skills/agent-system-development"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  printf 'Already exists  %s\n' "$dest"
else
  mkdir -p "$HOME/.agents/skills" && cp -R ./agent-system-development "$dest"
fi
```

For a single project, copy the entire [skill folder](agent-system-development/) into that project's `.agents/skills/` instead. Start a new Codex session and type `$agent-system-development`. The skill files are in Simplified Chinese. You can request an English response.

[Codex skill documentation](https://developers.openai.com/codex/skills/)

## Guides

[Skill entry point](agent-system-development/SKILL.md)

| Guide | What to investigate |
| --- | --- |
| [Design & information flow](agent-system-development/references/design-and-context.md) | Which facts reached the model? |
| [Agent behavior](agent-system-development/references/agent-behavior.md) | Was stopping justified? |
| [Tools & runtime](agent-system-development/references/tools-and-runtime.md) | What ran, what was delivered, and what can be retried? |
| [Host configuration](agent-system-development/references/host-and-configuration.md) | Which settings took effect on this request? |
| [Development & test isolation](agent-system-development/references/development.md) | Did the test run against the intended revision? |
| [Evaluation](agent-system-development/references/evaluation.md) | Did the change improve the user's outcome? |
