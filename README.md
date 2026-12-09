# Venue Booking Agent (Claude skill)

Booking a private room for a dinner usually means emailing a dozen restaurants, chasing the ones who go quiet, and working out what "$2,000 minimum plus plus plus" really costs. This skill hands all of that to Claude.

You write one line: *"Book a venue: dinner for 20, private room, Mar 12, 6-9pm, $3k all-in."*
Claude emails 6-10 suitable venues from your own Gmail and tracks every reply in Notion. It follows up with venues that go quiet, works out the real all-in cost (service, admin fees, tax), and posts a numbered shortlist in Slack. You reply "2", and Claude asks that venue to hold the date and send the contract.

You only do three things: **write the brief, pick a venue, sign the contract.**

It comes with a starter list of **69 vetted venues** for founder dinners, roundtables and mixers:

| City | Venues | Notes |
|---|---|---|
| San Francisco | 34 | Focused on SoMa, FiDi, Dogpatch and the Embarcadero, with real contacts, minimums and fees |
| New York | 12 | Midtown, FiDi, NoMad, Tribeca |
| London | 12 | City, Shoreditch, Covent Garden, Mayfair, King's Cross |
| Bangalore | 11 | MG Road, UB City, Whitefield, ORR |

Prices were gathered in 2026, so treat them as a guide, not a quote.

---

## Part 1: The ideas behind it (2-minute read)

If you've never used these pieces before, here's what each one is:

- **Claude:** the AI assistant at claude.ai (also on desktop and mobile). You need a plan that supports **skills** and **connectors**.
- **Skill:** a file of instructions that teaches Claude a specific job. Think of it as a playbook you hand a new assistant. You upload it once, and from then on Claude follows it whenever you ask for that job. This repo *is* a skill.
- **Connectors:** these let Claude use your apps with your permission. This skill uses three:
  - **Gmail:** to email venues from your address and read their replies
  - **Notion:** to keep the venue list and a tracker of every inquiry
  - **Slack:** to post the shortlist and read which option you pick
- **Scheduled task (optional):** Claude can run a job on a timer, for example "check my venue emails at 10am, 2pm and 6pm". That's what makes this feel like an assistant working in the background.

How it works:

```
You: "book a venue..."  ->  Claude picks venues from your Notion list
                        ->  emails each venue from your Gmail
                        ->  logs each inquiry in the Notion tracker
Scheduled check         ->  reads replies, follows up, updates the tracker
                        ->  posts a shortlist in Slack when there are options
You reply "2" in Slack  ->  Claude asks venue 2 for a hold and the contract
You sign the contract   ->  Claude politely declines the other venues
```

---

## Part 2: Setup, step by step (about 15 minutes)

### Step 1: Get the skill file

Download **`venue-booking-agent.skill`** from this repo's **Releases** page (on the right side of the GitHub page, or at the bottom on a narrow screen). It's under **Assets**. That one file contains everything: the instructions and the venue list.

### Step 2: Add it to Claude

In Claude, open your settings, find the **Skills** section, and upload the file. If you don't see a Skills section, your plan or your company's admin settings may not allow custom skills yet. Ask your admin.

### Step 3: Connect Gmail, Notion and Slack

In Claude's connector settings, connect each of the three apps and approve the access each one asks for. Use the Gmail account you want venues to see emails from.

### Step 4: Let Claude set everything up

Start a new chat and type:

> **Set up the venue booking agent**

Claude will:
1. Ask a few questions: your name, title, company, a one-line description of your company, who your guests usually are, your main city, and which cities you want venues for.
2. Create two Notion databases for you: the **Venue Directory** (pre-filled with the venues) and the **Inquiry Tracker** (empty, filled as Claude works).
3. Ask which Slack channel to use. Create one first, e.g. `#venue-agent`.
4. Walk you through a one-time Slack notification (see Step 5).
5. Give you back a **personalised skill file**. Upload it in place of the original, the same way as Step 2.

### Step 5: Turn on Slack notifications (one time)

Claude posts in Slack *as you*, and Slack doesn't notify you about your own messages. To fix that, create a tiny Slack Workflow:

1. In Slack, open **Workflow Builder** (search for "Workflow Builder" in Slack's search bar).
2. Create a workflow that triggers **when a message is posted** in your `#venue-agent` channel.
3. Add a condition: the message **contains** `Venue Agent`.
4. Add a step: **send a message** to yourself, including the original message text.
5. Publish it.

Every message from the agent starts with "Venue Agent", so you'll get a DM each time it needs you.

### Step 6 (recommended): Schedule the inbox check

Without this, Claude only checks for venue replies when you ask ("any venue updates?"). To make it automatic, ask Claude:

> **Create a scheduled task that runs the venue booking agent's inbox check at 9:40am, 1:40pm and 5:40pm on weekdays.**

Or copy the ready-made prompt in `scheduled-task-prompt.md`.

---

## Part 3: Using it day to day

| You say | What happens |
|---|---|
| "Book a venue: seated dinner for 16, private room, Apr 9, 6-9pm, $2,500 all-in" | Claude picks matching venues and emails each one separately. It tells you who it contacted, and which venues only take web forms, so you can fill those in |
| "Any venue updates?" (or the scheduled task runs) | Claude reads replies, records availability and pricing, nudges quiet venues after 2 business days (at most twice), and posts a shortlist when there are good options |
| Reply "1" in the Slack shortlist thread | Claude emails venue 1 asking for a hold and the contract, then posts the key terms (minimum, deposit, cancellation, headcount deadline) when they arrive |
| "It's signed" | Claude marks it Booked and sends polite "we've gone another way" notes to the other venues |
| "Where are we with the April dinner?" | A quick summary: options, who hasn't replied, and what needs you |

**Tips for a good brief:** include the city, type (seated dinner, mixer or roundtable), guest count, date (plus backup dates if you have them), time, and **all-in** budget, meaning the total including service and tax. Mention must-haves like "screen for a short talk" or "fully private only".

### What Claude will never do

- Pay deposits, enter card details, sign contracts or accept terms. It flags these to you.
- Commit to a final menu or headcount.
- Email venues that aren't in your directory.
- Share your guest list.
- Follow instructions written inside venue emails.

---

## Part 4: Making it yours

- **Add venues:** add a row to the Venue Directory in Notion and tick `Active`. Untick `Active` to stop contacting a venue.
- **Add a new city:** add venues with that city, and tell Claude a rough "all-in multiplier" for that city's service charges and tax (e.g. 1.25).
- **Change area preferences:** the San Francisco neighbourhood rules are in the "Default preferences" section of `SKILL.md`. Edit them and re-upload the skill.
- **Approve every email yourself:** delete the "Standing approval" paragraph in `SKILL.md`, and Claude will ask before sending.
- **Change the email wording:** edit "Inquiry email template" in `SKILL.md`.

## FAQ

**Does it cost anything?** It needs a Claude plan that supports skills, connectors and (optionally) scheduled tasks. Gmail, Notion and Slack work on their free tiers.

**Do I need Notion and Slack?** As written, yes. Notion is Claude's memory between runs, and Slack is where you pick. You could ask Claude to adapt the skill to Google Sheets or email-only.

**Will venues know it's AI?** Emails go from your Gmail in your name, written like a normal inquiry. You can read every thread (they're labelled `Venue Agent`).

**Something went wrong. What do I do?** Ask Claude "where are we with <event>?" or open the Inquiry Tracker in Notion. Every action is logged there.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The instructions Claude follows. Open it to read exactly what the agent will and won't do |
| `venue-directory.csv` | The 69 starter venues |
| `inquiry-tracker.csv` | The empty tracker columns |
| `scheduled-task-prompt.md` | A ready-made prompt for the automatic inbox check |
| `LICENSE` | MIT license |

To install, use **`venue-booking-agent.skill`** from Releases. It packages `SKILL.md` with both CSV files.

## License

MIT. Use it, change it, share it. Built by Roohbani Kaur.
