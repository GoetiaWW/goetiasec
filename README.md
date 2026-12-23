# /goetiasec

A reusable Codex skill for reviewing 27 security controls before shipping a website, API, desktop app or installer.

## Install

Clone this repository into your personal Codex skills folder.

```sh
git clone https://github.com/GoetiaWW/goetiasec.git ~/.agents/skills/goetiasec
```

Open a new Codex session in the project you want to review. Try this prompt.

> $goetiasec Review this project before release. Use local tests and report all 27 results. Keep the review read-only.

## What you get

Each control gets a status, supporting evidence and any remaining action. The review distinguishes local fixes from deployed changes. It covers authentication, data access, browser protections, dependencies, exposed credentials and release integrity.

Read the [full checklist](SKILL.md). Use it on projects you own or have permission to review. Keep reports private and remove sensitive details before sharing findings.

This skill guides a review. It cannot certify that a product is secure.
