# Discord Ban Appeal Review

Weighs a ban, mute or timeout appeal against your rules and evidence, recommends an outcome and drafts the reply.

A skill for Claude. It works with pasted or exported text, so no bot is required.

**Created by [infamouskun](https://linktr.ee/infamouskun)**

## Features

- Checks each claim against the evidence
- Recommends one of five outcomes, with a confidence level
- Drafts a respectful reply that protects reporters

## Install

### Claude on the web or desktop

1. Download [discord-ban-appeal-review.zip](discord-ban-appeal-review.zip) from this repository. Do not unzip it.
2. In Claude, open **Plugins › Add › Upload plugin** and choose the file. Some organizations show **Customize › Skills** instead.
3. Turn the skill on.

### Claude Code

Unzip `discord-ban-appeal-review.zip` into `~/.claude/skills/`.

## What's new in 1.1.0

- Reads text copied from Discord correctly, including grouped messages, server tags and edits
- Checks whether a punishment step was skipped, separates member reports from logs, and avoids hinting at who reported
- Output fits Discord: no tables, and long text is split at the 2,000-character limit

## Try it

> Review this ban appeal. Here are the message and the logs.

Then paste the messages, notes or rules you want Claude to work from.

## Responsible use

- A human moderator should always make the final decision.
- Share only messages you are allowed to share, and remove private details first.

This is an independent project. It is not affiliated with or endorsed by Discord or Anthropic.

## Links

More from the creator: [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
