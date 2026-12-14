# Agent System Development

**English** · [简体中文](README.zh-CN.md) · [Try it](#try-it) · [Install](#install) · [Watch 11 cases](#watch) · [Guides](#guides)

## A Codex skill built for designing complex agent systems

Before you add another agent, ask two questions. **Which steps can skip the model entirely? What does the next agent actually need to read?**

- **Give deterministic work to code.** Parse records, deduplicate by ID, count and write files without a model call. Ask an agent to judge whether two differently worded reports describe the same problem.
- **Pass only a summary and reading instructions between agents.** Keep raw data, full analyses and evidence in files. Point the next agent to the few records that could change its decision.

## Try it

You have 10,000 customer reports and room for three fixes in the next release. Three agents keep reading the same reports and copying the same counts. How many agents do you actually need?

Paste this into Codex with GitHub access. No installation or dataset required.

```text
Read https://github.com/QianMeixia/agent-system-development/blob/main/agent-system-development/SKILL.md
Use the skill to redesign this multi-agent system. Reply in English. Don't edit files.

A reads 10,000 reports, deduplicates by ID, counts them and forwards every report to B.
B groups reports by meaning and sends the full analysis and raw reports to C.
C recounts everything and chooses three problems to fix in the next release.

Which steps can code handle directly? Where do we still need judgment?
Keep large outputs in files. Pass only summaries and reading instructions between agents.
Show the new data flow, one handoff message and how the recipient verifies the evidence.
```

<details>
<summary><strong>Compare designs. Do you still need Agent A?</strong></summary>

| Owner | Work | Output |
| --- | --- | --- |
| Import script | Parse reports, deduplicate by ID and preserve the original text | `feedback.jsonl` |
| Analysis agent | Group reports by meaning in batches and flag ambiguous cases | `groups.jsonl` with issue IDs, report IDs and reasoning |
| Aggregation script | Count unique report IDs per issue and index the evidence | `counts.csv` and `evidence/{issue_id}.jsonl` |
| Decision agent | Weigh severity, frequency and counterexamples to prioritize fixes | `priorities.md` |

The import script covers everything A did. Remove that model call. Here’s the entire message B sends to C.

> **Summary** — F17 may conflate duplicate charges with duplicate notifications. Combining them could inflate the number of customers charged twice.  
> **Next check** — Read R42 and R87 in `evidence/F17.jsonl`. Check whether each report shows a second charge or just a second alert. If you can’t tell, flag the issue for review before ranking it.

These IDs are illustrative. Both agents need access to the same run’s files. If a file is unavailable, identify the missing evidence and leave the claim unverified.

</details>

If Codex cannot open the link, [install the skill](#install) and replace the first line with `$agent-system-development`.

## Try it in your repo

```text
$agent-system-development
Trace a real multi-agent workflow in this repo. Sketch the current and proposed data flows.
Find model calls that code can replace and large messages passed repeatedly between agents.
Cite files and functions. Show a shorter handoff, file paths and when to read each file.
How would you compare model calls, total cost and quality on the same tasks?
Reply in English. Don't edit files.
```

## Watch

**Three failures in 52 seconds** · See how an agent passed a check by stripping 81 line numbers from its citations.

https://github.com/user-attachments/assets/c30e2c9b-5991-4f5d-9b56-0990a8349cd0

<details>
<summary>Watch all 11 cases · 3:20</summary>

https://github.com/user-attachments/assets/a6c84a5e-85f7-44da-88c9-1a577f901a26

</details>

The skill draws on **148 lessons across nine areas** from one project's development history. Here are three more ways to put them to work.

| When you see this | Ask Codex |
| --- | --- |
| A tool times out | How can I tell whether the first call took effect before retrying? |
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
