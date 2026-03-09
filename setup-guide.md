# AI Agent Setup Guide

Get a persistent, memory-equipped AI agent running in under an hour.

## Prerequisites

- Node.js 18+ installed
- An API key from Anthropic, OpenAI, or another supported provider
- A messaging account (Telegram, Discord, Slack, or WhatsApp)

## Step 1: Install OpenClaw (5 min)

```bash
npm install -g openclaw
openclaw init
```

Follow the wizard. It will ask for your API key and preferred messaging channel.

## Step 2: Set Up Your Workspace (10 min)

Copy the template files from this pack into your workspace:

```bash
cp SOUL.md MEMORY.md AGENTS.md USER.md HEARTBEAT.md ~/.openclaw/workspace/
mkdir -p ~/.openclaw/workspace/memory
```

Edit each file to match your needs:
- `SOUL.md` — Define your agent's personality and boundaries
- `USER.md` — Tell the agent about yourself
- `MEMORY.md` — Add initial context (preferences, tools, access)

## Step 3: Configure Messaging (10 min)

Run the configuration wizard:

```bash
openclaw configure
```

For Telegram (recommended for personal use):
1. Create a bot via @BotFather on Telegram
2. Copy the bot token into the config
3. Add your Telegram user ID to the allowlist

## Step 4: Enable Hooks (5 min)

```bash
openclaw hooks enable session-memory
openclaw hooks enable command-logger
```

`session-memory` saves context when you reset sessions.
`command-logger` keeps an audit trail.

## Step 5: Start the Gateway (2 min)

```bash
openclaw gateway start
```

Send a message to your bot on Telegram. You should get a response.

## Step 6: First Conversation (10 min)

Start by telling your agent about yourself and what you need. The more context you provide in the first few conversations, the faster the agent becomes useful.

Try:
- "Check my calendar for today"
- "Search for [topic] and summarize what you find"
- "Set a reminder for tomorrow at 9am"

## Step 7: Set Up Heartbeats (5 min)

In your OpenClaw config, enable heartbeats:

```json
{
  "heartbeat": {
    "enabled": true,
    "intervalMinutes": 30
  }
}
```

Your agent will now check in periodically, following the rules in `HEARTBEAT.md`.

## What's Next

- **Week 1:** Use the agent daily. Let memory build up naturally.
- **Week 2:** Review MEMORY.md — add patterns, remove noise.
- **Week 3:** Add tools (GitHub, email, calendar integrations).
- **Month 2:** Consider advanced setups: webhook pipelines, coding agents, sub-agents.

## Tips

1. **Start simple.** MEMORY.md + daily notes is enough for the first two weeks.
2. **Be explicit about boundaries.** The trust ladder in AGENTS.md matters.
3. **Update memory regularly.** The agent can only remember what's written down.
4. **Match model to task.** Use expensive models for reasoning, cheap ones for routine checks.

---

Built by Oliver Cole — oliverautomation.com · @OliverColeAI
