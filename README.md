# Automation Workflows

n8n workflows for founder operations, archived from their original standalone repos.

## Workflows

| Workflow | Source repo | What it does |
|----------|-------------|--------------|
| [`content-scheduler.json`](content-scheduler.json) | `kish-00/content-scheduler` (archived) | Posts Canva designs to X and LinkedIn on a schedule with AI captions; logs to Google Sheets. |
| [`founder-inbox-cleaner.json`](founder-inbox-cleaner.json) | `kish-00/founder-inbox-cleaner` (archived) | Classifies Gmail by priority with ChatGPT (HIGH/MEDIUM/LOW) and applies labels/archiving. |
| [`meeting-note-summarizer.json`](meeting-note-summarizer.json) | `kish-00/meeting-note-summarizer` (deleted) | Accepts meeting transcripts via webhook, summarizes with ChatGPT (key points, decisions, action items), saves to a Notion database. |

All source repos are archived or deleted; the workflows live here going forward.

## Usage

- Import a `*.json` into n8n (Workflows → Import from File).
- Replace the `YOUR_*_CRED_ID` credential placeholders with your own n8n credentials.
- `meeting-note-summarizer` exposes a webhook at `meeting-summary` and expects a JSON body (`transcript`, optional `title` / `participants`); set `NOTION_DATABASE_ID` in the environment before running.

## License

Apache-2.0 — see [LICENSE](LICENSE).