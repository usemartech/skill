# skill

> **This skill has moved.** Since 30 Dec 2026 it is named `agentc` and lives at https://github.com/usemartech/agentc. Install it from there: the README of that repository has the steps, and it says how to remove this one.
>
> This repository and the `crmagentic` skill in it are kept so that existing installs and old links go on working. They get no more updates. If https://github.com/usemartech/agentc does not open for you, it is not open to your account yet: the steps below still work, and the team that runs your CRM can tell you when to move.

A skill that helps an AI client use a crmagentic workspace through its MCP server: what to ask the AI to do, what to do by hand in the app, and where each setting is.

The skill is in the `crmagentic/` folder: `SKILL.md` and its `references/`. It covers sixteen jobs: build a form, build a landing page (with funnels, blog posts and chatbots), draft an email (with campaign drafts, sources and the content calendar), make a custom block for emails, find and move contacts and deals (with tags, tasks, products and personas), build a list (with lead scoring, website tracking and dynamic content), build a workflow (with saved views, custom fields, tags and snippets), set up a pipeline, set up webhooks and background jobs (outgoing webhooks and job schedules), receive events from another system (incoming webhooks: one header with a secret, or how a sender signs, a test event that proves the settings, rules that turn its events into contacts, and the Webhook received workflow trigger), brief the other system's developer (the brief the CRM makes for whoever builds the sender), research a contact or company, do design work handed to the AI client, check how things are going (the numbers the tools read, and the screen for every report), read Xero invoices and payments (no tool reads Xero, so the read goes back to the person at Settings → Xero), and undo a mistake. It names every tool the MCP server has. It also has a map of every screen and setting, the rules the AI client follows, and, for each job, what to do when a tool refuses.

This repository is generated from the crmagentic user guide and a reviewed set of opinion files. Do not edit it by hand; changes are overwritten on the next release. Report problems as issues.

## Before you install

Connect your AI client to your workspace first. In the app, go to **Settings → MCP server** and follow **Connect your AI client**. Only an admin can issue a key. A **read only** key can look things up; a **read + write** key can also make drafts and changes.

## Install

### Claude Code

For yourself, in every project:

```sh
git clone --depth 1 https://github.com/usemartech/skill.git /tmp/usemartech-skill
mkdir -p ~/.claude/skills
cp -R /tmp/usemartech-skill/crmagentic ~/.claude/skills/
```

For one project only, copy the folder to `.claude/skills/crmagentic/` in that project instead. Start a new Claude Code session, then ask, for example: *Build a welcome workflow for new contacts as a draft.*

### Claude.ai and Claude Desktop

Download `crmagentic.zip` from the latest release on this repository. In Claude, open **Settings → Capabilities** and upload the zip under **Skills**.

### Other AI clients

A client that reads skills as a folder with a `SKILL.md` takes the `crmagentic/` folder as it is. Put it where that client keeps its skills.

## Versions

The skill names the crmagentic version that it was built for. When it connects, it compares that with the version the workspace reports. If they differ, it tells you to update the skill, and it follows the tools' own descriptions where the two disagree. To update, repeat the install with the latest release.
