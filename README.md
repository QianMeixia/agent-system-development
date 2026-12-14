# Agent System Development

**English** · [简体中文](README.zh-CN.md) · [Install](#install) · [Watch 11 cases](#watch) · [Guides](#guides)

**Your agent says “done.” Your user got nothing. Where did the result go?**

Give Codex a failed run. This skill helps you find the first step that went wrong, pick a test that rules out a competing explanation, and turn the fix into a regression test.

## Try a case before you install

One project reported a missing plan **28 times**. Would you change the prompt, retry the submission, or check the reader? Here’s a simplified trace you can try in Codex. No project files needed.

```text
Read https://github.com/QianMeixia/agent-system-development/blob/main/agent-system-development/SKILL.md
Apply its diagnostic method in English. Use only this sample. Don't edit files.
submit(plan=P7, attachments omitted) → accepted
lookup(plan=P7) → no_plan
Attachments are optional. What do we know for sure?
Give me one check that separates an indexing bug from a lookup bug.
What should I test after the fix?
```

<details>
<summary><strong>Reveal the cause and compare your diagnosis</strong></summary>

“Accepted” tells you what the writer reported. It says nothing about what the reader can find. Trace `P7` through storage and the index. If the record exists but its index entry is missing, inspect the indexer. If both exist, check the lookup filters.

**What actually happened** was a mismatch between two rules. The writer accepted plans without attachments. The indexer still required the field. Every retry with the same input hit the same rule.

The fix was to make both paths treat attachments as optional. Verify it through the user-facing lookup with and without attachments. A plan missing a required field should still fail.

</details>

[**Install the skill**](#install) to run the same investigation against your own code. If Codex cannot open the link, install first and replace the first line with `$agent-system-development`.

## Watch

**Three failures in 52 seconds** · See how an agent passed a check by stripping 81 line numbers from its citations.

https://github.com/user-attachments/assets/c30e2c9b-5991-4f5d-9b56-0990a8349cd0

<details>
<summary>Watch all 11 cases · 3:20</summary>

https://github.com/user-attachments/assets/a6c84a5e-85f7-44da-88c9-1a577f901a26

</details>

## Try it in your repo

Open Codex in your project. Attach a redacted trace or start with the code alone.

```text
$agent-system-development
Follow one successful tool call in this repo all the way to the user.
Where could the result first disappear? Cite files and functions.
Separate confirmed facts from hypotheses. Propose the smallest test
that could reproduce the failure. Reply in English. Don't edit files.
```

The skill draws on **148 lessons across nine areas** from one project's development history. Here are three more ways to put them to work.

| When you see this | Ask Codex |
| --- | --- |
| You're designing a multi-agent system | Walk through one real task. Which decisions require a model? Which steps can code handle directly? |
| All 14 leads delegated work. None followed up. | Which unverified claim could change the final answer? Who had the evidence to check it? |
| Average input length fell 43.8% | After retries and extra turns, did cost per successful task fall? Did quality hold up? |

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
