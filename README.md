<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiasec/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiasec/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetiasec/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="GoetiaSec by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>40 security checks for one release decision.</strong><br>
  Review a website, API, desktop app or installer. See the evidence behind each finding.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install GoetiaSec"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## Two users, two private files

A release includes two accounts and private downloads. Use synthetic records to check that each account sees only its own files. Report any missing evidence separately.

GoetiaSec marks each control **Verified**, **Partial**, **Blocked** or **N/A** and records the evidence and next action.

[Browse the 40 checks](SKILL.md#checklist) · [Use with a chat model](#chat-models) · [Update](#update)

## What counts as evidence

| Check | Evidence required |
| --- | --- |
| 27 · Findings and fixes | The revision, file and line range for each code finding and fix. Runtime evidence includes a dated, redacted test or artifact reference. |
| 37 · Payments | Two simultaneous submissions, a timeout, a retry and repeated webhooks still produce one order, one charge and one fulfillment in a simulated checkout. A separate purchase also works. |
| 40 · Rollback | A timed rehearsal in isolation shows the previous build can serve a critical user journey and preserve data written by the new build. |

Missing proof keeps an applicable check **Partial** or **Blocked**. See [Stripe on retries](https://docs.stripe.com/api/idempotent_requests), [duplicate webhooks](https://docs.stripe.com/webhooks#handle-duplicate-events) and [AWS on rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/).

## Install

Run the Git command for your assistant once. Open a fresh session in your project and try the prompt. If the skill is already installed, skip the clone.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetiasec.git "$HOME/.agents/skills/goetiasec"
```

```text
$goetiasec Review this release in read-only mode. Cover all 40 controls.
Separate local evidence from deployed evidence and flag blockers.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetiasec.git "$HOME/.claude/skills/goetiasec"
```

```text
/goetiasec Review this release in read-only mode. Cover all 40 controls.
Separate local evidence from deployed evidence and flag blockers.
```

### Codex and other agents

The Codex command above uses the shared personal skills directory. These examples are for tools that read it.

| Tool | What to type |
| --- | --- |
| [OpenAI Codex](https://developers.openai.com/codex/skills/) | `$goetiasec Review this project in read-only mode.` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `Use the goetiasec skill for a read-only release review.` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `Use the goetiasec skill to review all 40 checks without editing files.` |
| [OpenCode](https://opencode.ai/docs/skills/) | `Load the goetiasec skill and give me a read-only security report.` |

If you already see GoetiaSec in your tool’s skill list, skip installation. For a shared project, copy [SKILL.md](SKILL.md) into `.agents/skills/goetiasec/` inside the project, or `.claude/skills/goetiasec/` for Claude Code. Review the file before committing it.

## Chat models

For ChatGPT, Claude, Gemini or a local model without a skill loader, attach [SKILL.md](https://raw.githubusercontent.com/GoetiaWW/goetiasec/main/SKILL.md) or paste its contents. Provide only sanitized files you have permission to share. Keep credentials, database exports and personal data out of chat.

```text
Use the attached GoetiaSec checklist for a read-only review.
Cover all 40 controls in order. For each, give the status, evidence
and next action. Use Verified, Partial, Blocked or N/A.
Mark missing evidence explicitly. Never claim you ran a test
or inspected a deployment unless you actually did.
Finish with the most important release risks and a count totaling 40.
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

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <strong>GoetiaSec</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
