# Inbox triage on n8n

A self-hosted n8n workflow that reads my real inbox, decides which messages deserve my attention, and pushes only those to Telegram.

I did not want another dashboard. I wanted fewer things to check.

## What it does

```
Watch Inbox (IMAP) -> Clean Email (Code) -> AI Classify (HTTP, local LLM) -> Extract Result (Code) -> Needs Alert? (If) -> Telegram Alert
```

1. **Watch Inbox** reads new mail over IMAP every minute. Messages are left unread, so nothing changes in the mailbox.
2. **Clean Email** strips HTML, `<style>` blocks, CSS that survived tag removal, and invisible padding characters used by marketing templates. Body is cut to 2000 characters.
3. **AI Classify** sends the cleaned text to a local model with `format: "json"` and gets back category, priority, summary, action flag, deadline and a confidence score.
4. **Extract Result** parses that JSON, then applies deterministic overrides on top of it.
5. **Needs Alert?** passes only P1 and P2.
6. **Telegram Alert** sends priority, summary, sender and subject.

## The one design decision that matters

The model decides **what the email is**. Code decides **what happens to it**.

On the first real run, two identical Google security alerts came back as P3 and P4. Same input, different priority, at temperature 0.1. That is not a model problem, it is a design problem: I had asked a probabilistic system to make a decision that should not be probabilistic.

So the overrides live in code, not in the prompt:

```javascript
// security never drops below P1
if (p.category === 'security') { p.priority = 'P1'; p.action_required = true; }

// a deadline of today is money on the move
if (p.deadline && String(p.deadline).slice(0, 10) === today && p.priority !== 'P1') { p.priority = 'P1'; }
```

The model still does the fuzzy part, which is reading an email and saying what it is. It does not get a vote on whether I am woken up.

## Measured on a real inbox

| | |
|---|---|
| Messages in one run | 20 |
| Filtered as noise | 16 |
| Escalated to Telegram | 4 |
| Model latency, warm | 4.1 s per message |
| Model latency, cold start | 21 to 45 s |

The 4 alerts were one API key expiring the same day and three Google sign-in notices.

A useful side effect: this inbox contains no customer email at all. It is newsletters, product notices and notifications. A triage system that only escalates is useless. This one has to suppress, and it does.

## Deterministic by design, honest about prompt engineering

The prompt injects today's date. Without it the model invented dates:

- without `Today is Friday, 2026-12-04`, "by Friday" became `2026-12-08`
- with it, the same email returned `2026-12-11`

That single line changed the output. It should be generated from `now()` rather than hardcoded, and in this export it is hardcoded for reproducibility.

## Second workflow, no AI at all

`ticket-triage.json` is a webhook that classifies support tickets into bug, billing, configuration or feature, and returns a JSON contract:

```json
{
  "ticket_id": "TCK-16HA4O",
  "category": "bug",
  "team": "engineering",
  "severity": "critical",
  "priority": "P1",
  "sla_hours": 4,
  "due_at": "2026-12-04T15:19:48.286Z",
  "escalated": true,
  "confidence": 0.9,
  "status": "routed"
}
```

Keyword rules, a severity/impact priority matrix, computed SLA deadlines, and a ticket ID derived by hash so duplicate submissions collapse. When nothing matches, it returns `status: "needs_human_review"` with `confidence: 0.2` instead of guessing.

That one has no model because a wrong guess there costs money and has to be explainable line by line.

## Setup

Requires a running Ollama and a Telegram bot.

```bash
ollama pull gpt-oss-20b
```

Two placeholders need replacing after import:

- `YOUR_TELEGRAM_CHAT_ID` in the **Telegram Alert** node, with your own chat ID.
- `YOUR_OLLAMA_HOST` in the **AI Classify** node, with the address where Ollama listens.

Credentials to create in n8n:

- **IMAP** for the mailbox. Gmail needs an app password, not the account password.
- **Telegram** with a bot token from @BotFather. Open a chat with the bot and press Start, or the node fails with `chat not found`.

### Why IMAP and not the Gmail node

The Gmail trigger needs an OAuth client of your own, and Google only accepts a plain `http://` redirect on `localhost`. This instance is published on a LAN address, so the callback never completes. An app password over IMAP does the same job in three minutes. For a prototype, that was the right trade.

## Limitations

- Positional pairing: Extract Result matches model output to the original email by index. If one HTTP call fails mid-batch, subjects shift. Fix would be to carry a message ID through the prompt.
- No deduplication yet. The same email seen twice produces two alerts.
- No persistence. Nothing is logged, so there is no history and no SLA metrics. A Data Table node with ticket state was the next step.
- Single-user, single-mailbox. No multi-tenant anything.
- Language assumption: the prompt is English, the mailbox is Romanian, and it handled both. Not tested beyond those two.

## Why this repo exists

I built it while applying for a Technical Account Manager role at n8n. It is here because a workflow file is checkable and a claim in an application is not.
