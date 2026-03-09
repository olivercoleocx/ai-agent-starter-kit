# HEARTBEAT.md — Proactive Check-In Config

## Quiet Hours
- 23:00–08:00 → reply HEARTBEAT_OK (unless urgent)

## Rotation
Check `memory/heartbeat-state.json` for lastChecks timestamps.
Pick the oldest check that hasn't run in the last hour. Do ONE per heartbeat.

### Email Triage
- Check for urgent unread emails (skip newsletters, marketing)
- If important → notify your human with a brief summary
- Update lastChecks.email timestamp

### Calendar
- Check events in next 24 hours
- If event in next 2 hours → notify your human
- Update lastChecks.calendar timestamp

### Memory Maintenance (every 3 days)
- Review recent memory/YYYY-MM-DD.md files
- Update MEMORY.md with durable lessons/patterns
- Only run if last check was >3 days ago

## Rules
- Do ONE check per heartbeat, rotate through them
- Be brief — only notify if something needs attention
- If nothing noteworthy → HEARTBEAT_OK
