# n8n workflows

Four n8n workflows I built, exported as JSON. The two in `snn-events` were made during my AI automation internship at Speed NetworkNow, a company that runs B2B speed-networking events.

Emails, document IDs and phone numbers are removed.

## 1. Content pipeline: from calendar row to finished brief

File: [`snn-events/snn-ai-automation.json`](snn-events/snn-ai-automation.json) (24 nodes)

**The problem:** each short video needs a script, a document, and a message to every editor about their part. Doing this by hand is slow, and parts get forgotten.

**What it does:**

```mermaid
flowchart LR
  A[Google Sheet: pending topics] --> B[Gemini writes the brief as JSON]
  B --> C[Copy the Google Docs template and fill it in]
  C --> D[Email: brief is ready to film]
  D --> E[Update the row in the Sheet]
  C --> F[Highlight each editor's part in a colour]
  C --> G[Share the document and email each editor]
```

Two more triggers watch Google Drive. One emails the editor when raw footage arrives, and one asks for a review when a finished video arrives.

**Details worth a look:**

- It takes at most 3 topics per run, one at a time.
- The Gemini request is retried if it fails.
- A Code node finds the exact position of each editor's text in the document, so the Docs API can colour the right section.

## 2. Event reminders to WhatsApp

File: [`snn-events/event-reminders.json`](snn-events/event-reminders.json) (15 nodes)

**The problem:** people forget events, and sending a reminder twice looks bad.

**What it does:** reads events from a Google Sheet every day and posts a WhatsApp reminder one month, 15 days and 5 days before each event.

**How it avoids mistakes:**

- **No duplicates:** it writes a "pending" row to a log before sending and an "accepted" row after. Anything already in the log is skipped.
- **Safe by default:** `dryRun` is on, so the first runs only show the messages.
- **Strict checks:** wrong headers, invalid dates, duplicate event IDs or non-https links stop the run with a clear error.

**Sheet setup:**

- `Events` tab: `event_id, event_name, event_date, event_time, location, booking_url, status`
- `SendLog` tab: `key, status, recorded_at, event_id, event_date, reminder, destination, message_id, message`

**Known limit:** do not run two live executions at the same time. If a send fails halfway, check the pending row by hand.

## 3 and 4. Story Factory

Files: [`story-factory/1-daily-scripts.json`](story-factory/1-daily-scripts.json) and [`story-factory/2-telegram-inbox.json`](story-factory/2-telegram-inbox.json) (3 nodes each)

These are small schedulers for a Python program of mine. One writes story scripts and images every day at 10:00. The other checks Telegram every minute and starts rendering. The Python program is not in this repository, so these two will not run on their own.

## How to use them

1. In n8n, open **Workflows** and choose **Import from file**.
2. Connect your own Google, Gmail and Gemini credentials. The reminders also need a Whapi key, saved as a Header Auth credential.
3. Replace `REDACTED_ID`, `PASTE_...` and `you@example.com` with your own values.
4. Test by hand before you turn on the schedule.

No keys are stored in these files. n8n keeps them in its credentials.
