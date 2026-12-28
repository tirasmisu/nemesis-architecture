# Nemesis: System Architecture & Documentation

> **Note:** This repository is the public architecture and system design showcase for **Nemesis** ([nemesisbot.xyz](https://nemesisbot.xyz/)). The core application repository is private.

Website: [nemesisbot.xyz](https://nemesisbot.xyz/) · [Features](https://nemesisbot.xyz/features) · [Commands](https://nemesisbot.xyz/commands) · [Compare vs MEE6/Dyno/Carl-bot](https://nemesisbot.xyz/compare) · [No Administrator](https://nemesisbot.xyz/no-administrator) · [MEE6 Alternative](https://nemesisbot.xyz/mee6-alternative) · [Pricing](https://nemesisbot.xyz/pricing) · [Invite](https://nemesisbot.xyz/invite)

## Overview

[Nemesis](https://nemesisbot.xyz/) is a production moderation platform for Discord. It handles commands, logs, tickets, and automod in real time, and it scales across many servers with a sharded bot process. Each server keeps its own layout and settings. Staff use a web dashboard for the same data the bot writes.

- **Scope:** 69 slash commands and 6 right-click context menus (75 total) across 28 modules — **22 modules free forever** with no member cap, no time limit, and no card.
- **No Administrator permission:** Uses 25 individual scoped permissions (4 required groups) instead of requesting Discord's `Administrator` flag.
- **Key workflows:** Direct MEE6 XP migration via `/importxp` (plus Arcane export and CSV), DM-based support tickets, ban appeals (Pro), raid protection, Quick Mod rule ladders, and Server Sync across linked servers (Elite).
- **In production:** Used by partnered Discord communities such as Tranium (~30,000 members).
- **Operated by:** [Ordonez Technologies](https://ordoneztechnologies.com/) ([Eduardo Ordoñez](https://eduardoordonez.com/)). Not affiliated with unrelated products or bots named Nemesis on other domains (such as `nemesisbot.dev`).

## Tech Stack & Infrastructure

* **Backend:** Node.js, discord.js (Gateway)
* **Database:** MongoDB for per-server settings, moderation logs, tickets, and XP. Local JSON for a few hot reads (word lists, open tickets).
* **Processes:** Sharded Discord bot, dashboard API, and the public website
* **Infrastructure:** Self-hosted Linux, PM2
* **Plans:** Free, Pro, and Elite. The bot and the website share one feature list.
* **Testing:** Jest, plus a Rust regression harness

## Runtime

Three processes share one MongoDB database. The website never calls Discord itself.

| Process | Role |
|---------|------|
| Discord bot | Production starts a sharding manager. One worker runs per Discord shard and handles slash commands, gateway events, XP, voice channels, mutes, and logging. A single process is used for development. |
| Dashboard API | A separate Express process. It serves auth, settings, tickets, live channel watch, and billing. Every Discord call from the API goes through one rate-limited REST client. |
| Website | Marketing pages and the staff dashboard at [nemesisbot.xyz](https://nemesisbot.xyz/). |

Background work that has to hit Discord (restoring channel access, granting level roles) is queued and sent to the shard that owns that server. The queue stays in-process unless Redis is configured, in which case jobs survive a worker restart.

### Where a server's layout lives

After `/setup`, that server's channel and role IDs live in MongoDB. The bot keeps a short-lived in-memory copy so message handling does not query the database every time. The dashboard edits the same documents from the API process, and the bot refreshes its copy.

There is no Administrator permission. The bot asks only for the permissions its modules use.

## `/setup`

Only the Discord server owner can run it. There are three paths:

1. **Create it for me.** Nemesis builds the recommended roles, categories, and channels. A later run reuses the saved IDs, so a renamed channel is not duplicated.
2. **Use what I have.** For a server that already has a layout. Nemesis fills each slot from an existing channel or role (saved ID first, then by name). It lists what is still missing — required logs, tickets, rules, general, and staff chat, plus optional extras — and asks the owner to create the gaps, leave them empty, or finish them in the dashboard. Creating the gaps does not hide or delete the server's other channels.
3. **I'll map it.** Nothing is created. The owner assigns each slot on the dashboard Channels tab.

If Nemesis is re-invited and saved roles were renamed or moved, it asks whether to restore the recommended names and order or keep the server's. Missing roles are recreated either way.

## Engineering Highlights

### Modular Command Architecture

Commands use a shared class hierarchy (`BaseCommand` and `ModerationCommand`). That layer handles validation, deferral, errors, permission checks, and moderation logging so each command only implements its own action. Staff rank runs from the server owner down through admins, senior moderators, moderators, helpers, and trial helpers. A member can only act on someone below them.

### Event-Driven Processing

Gateway handlers cover messages, member joins and leaves, voice state, reactions, roles, and channels. Those events drive logging, automod, XP, tickets, and join-to-create voice channels.

### Data Persistence Layer

MongoDB holds moderation history, tickets, XP, billing, and each server's settings. A few time-sensitive lists stay in local JSON so the hottest reads do not wait on a database round trip.

## Application Interfaces

### 1. Production Environment (Live)

Nemesis runs on a self-hosted Linux host. PM2 supervises the sharded bot and the dashboard API.

![Terminal/PM2 Architecture](assets/pm2-status.png)

### 2. Web Dashboard

The live dashboard reads and writes the same MongoDB documents as the bot. Server staff configure modules, map channels, review logs, and work tickets without giving the bot Administrator.

![Dashboard Overview](assets/dashboard-overview.png)

### 3. Dashboard Surfaces

**Server picker.** One login can manage many Discord servers. Each server has its own plan and its own settings.

![Server Selection](assets/dashboard-servers.png)

**Modules.** Toggles for the features that server is allowed to use. A module that the plan does not include stays locked.

![Modules Page](assets/dashboard-modules.png)

**Channels.** Per-channel automod overrides (link filtering, image-only, and similar), plus the channel map that tells Nemesis which existing channel fills each slot after a custom `/setup`.

![Channel Settings](assets/dashboard-channels.png)

**Quick Mod.** Punishment ladders and timeout lengths. Strikes escalate on a timer without a staff member typing each step.

![Quick Mute Settings](assets/dashboard-quick-mute.png)

**Logs and tickets.** Moderation history and open tickets, queried from MongoDB. Actions taken in Discord show up here, and staff can work tickets from the dashboard.

![Mod Logs](assets/dashboard-mod-log.png)
![Tickets](assets/dashboard-tickets.png)
