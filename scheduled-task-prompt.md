# Scheduled inbox check

Create a scheduled task in Claude (for example weekdays at 9:40 AM, 1:40 PM and 5:40 PM) with this prompt. Replace the `<...>` values first.

```
Run the venue booking agent's inbox check for <Your Name> (<you@yourcompany.com>).

Load and follow the `venue-booking-agent` skill, Mode 2 (Inbox check). Slack messages go to
channel #<venue-agent> (<C0XXXXXXX>), and every message must start with "Venue Agent".

If nothing changed, don't post. Do not contact venues outside the directory or start outreach
for new events in this run. End with a short summary of what changed.
```

Tip: ask Claude to turn on push notifications for the task, so you only hear from it when something needs you.
