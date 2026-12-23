![GoetiaSecurity — 27 security checks for every release](banner.png)

# GoetiaSec

Review a website, API, desktop app or installer before shipping. Get a numbered report with evidence, unresolved risks and the next action for each check.

[Read the 27 checks](SKILL.md) · [Claude Code](#claude-code) · [Codex and other agents](#codex-and-other-agents) · [Chat models](#chat-models)

## Claude Code

Run this once in PowerShell, macOS Terminal or a Linux shell with Git installed.

```sh
git clone https://github.com/GoetiaWW/goetiasec.git "$HOME/.claude/skills/goetiasec"
```

Open Claude Code in your project and run the [personal skill](https://code.claude.com/docs/en/skills).

```text
/goetiasec Review this project in read-only mode. Report all 27 checks with evidence.
```

## Codex and other agents

One install covers the tools below that read the shared personal skills directory. Run this command once, then start a fresh session in your project.

```sh
git clone https://github.com/GoetiaWW/goetiasec.git "$HOME/.agents/skills/goetiasec"
```

| Tool | What to type |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills/) | `$goetiasec Review this project in read-only mode.` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `Use the goetiasec skill for a read-only release review.` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `Use the goetiasec skill to review all 27 checks without editing files.` |
| [OpenCode](https://opencode.ai/docs/skills/) | `Load the goetiasec skill and give me a read-only security report.` |

If you already see GoetiaSec in your tool’s skill list, skip installation. For a shared project, copy [SKILL.md](SKILL.md) into `.agents/skills/goetiasec/` inside the project, or `.claude/skills/goetiasec/` for Claude Code. Review the file before committing it.

## Chat models

For ChatGPT, Claude, Gemini or a local model without a skill loader, attach [SKILL.md](https://raw.githubusercontent.com/GoetiaWW/goetiasec/main/SKILL.md) or paste its contents. Provide only sanitized files you have permission to share. Keep credentials, database exports and personal data out of chat.

```text
Use the attached GoetiaSec checklist for a read-only review.
Cover all 27 controls in order. For each, give the status, evidence
and next action. Use Verified, Partial, Blocked or N/A.
Mark missing evidence explicitly. Never claim you ran a test
or inspected a deployment unless you actually did.
Finish with the most important release risks and a count totaling 27.
```

A chat model can review what you provide. Checking a running build requires access to the relevant tools and test environment.

## Update

Use the command for the folder you cloned. Review upstream changes before loading the updated skill.

```sh
# Claude Code
git -C "$HOME/.claude/skills/goetiasec" pull --ff-only
```

```sh
# Codex and shared agents
git -C "$HOME/.agents/skills/goetiasec" pull --ff-only
```

## Scope

Use GoetiaSec on projects you own or have permission to review. Keep reports private. A review alone grants no permission to publish, send mail, rotate keys or change production settings. A passing report cannot guarantee security.
