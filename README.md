# IT Incident Response Automation: setup guide

Six workflows that run on the same n8n instance and call each other.

| File | Owner | What it does |
|---|---|---|
| IR-1-Monitoring.json | Member 1 | Pings services, second check, n8n Error Trigger, webhook alerts, recovery |
| IR-2-Incident-Manager.json | Member 2 | The hub: incident store, grouping, AI call, GitHub ticket, Slack call, closing, test service |
| IR-3-AI-Analysis.json | Member 3 | Scrubs logs, then Gemini gives severity, cause and next step |
| IR-4-Slack-Alerts-Escalation.json | Member 4 | Slack alert, Acknowledge / Approve buttons, 10 minute escalation |
| IR-5-Slack-AI-Agent.json | Member 5 | Slack bot that answers questions in the incident thread (suggest only) |
| IR-6-Reports-Status-Page.json | Member 6 | Post-mortem Google Doc, AI cost, status page |

## How an incident flows

1. IR 1 sees a failure, waits 30 seconds, checks again, then sends it to IR 2 (`/webhook/monitoring-intake`).
2. IR 2 checks for an open incident on the same service. If there is one, it only adds 1 to `failure_count`. If not, it creates incident #N.
3. For a new incident only: IR 3 scrubs the logs and runs the AI, IR 2 opens the GitHub issue with the scrubbed logs, IR 4 posts the Slack alert and starts the 10 minute escalation timer, and IR 6 marks the service as down on the status page.
4. An engineer presses Acknowledge in Slack. IR 4 stops the escalation and tells IR 2. Approve is logged the same way.
5. IR 1 sees the service back up and sends `recovery`. IR 2 closes the issue, IR 4 marks the Slack alert resolved, and IR 6 writes the post-mortem.
6. Critical incident that nobody acknowledged: it stays open and Slack warns the channel. It closes as soon as someone presses Acknowledge.

## Setup, in this order

### 1. Import
In n8n: Workflows > Import from File, once for each of the 6 files.

### 2. Credentials (you need to add them again after importing)

| Credential | Nodes |
|---|---|
| Google Gemini (PaLM) API | IR 3: Analyze Logs with Gemini. IR 5: Gemini Chat Model |
| Slack API (bot token) | IR 4: every HTTP node that calls slack.com. IR 5: Get channel history, Get incident thread, Reply in thread |
| GitHub API | IR 2: GitHub: Create Issue, GitHub: Close Issue. IR 5: Get recent commits |
| Google Docs OAuth2 | IR 6: Google Docs: Create, Google Docs: Write |

### 3. Settings to edit

| Workflow | Node | Change |
|---|---|---|
| IR 2 | AI Analysis (IR 3) | Pick "IR 3 - AI Analysis" from the list |
| IR 2 | Slack Alert (IR 4) and Slack Resolve (IR 4) | Pick "IR 4 - Slack Alerts & Escalation" |
| IR 2 | Config | `github_enabled = true`, plus your owner and repo |
| IR 4 | Build Slack message | Incidents channel ID and on-call Slack user IDs |
| IR 4 | Read Slack channel, Can incident close? | Same channel ID (replace `C0123456789`) |
| IR 5 | Build context | Map each service name to its GitHub repo |
| IR 6 | Google Docs: Create | Google Drive folder ID |
| IR 6 | Normalize + Track AI Cost | Price per 1M tokens for your Gemini model |
| IR 1 | Services List | Add your real services (test-service is already there) |

### 4. Error workflow
In IR 2 to IR 6: Settings > Error Workflow > IR 1. Any crash in the system then becomes an incident too.

### 5. Slack app (one app for both features)
- Bot scopes: `chat:write`, `channels:history`, `app_mentions:read`
- Interactivity Request URL: `https://YOUR-N8N/webhook/slack-incident-actions`
- Event Subscriptions Request URL: `https://YOUR-N8N/webhook/slack-ai-agent`, bot event `app_mention`
- Invite the bot to the incidents channel

### 6. Activate all 6 workflows
The workflows keep their state (incidents, who is down, status page history) only while they are active. Manual test runs do not save it.

## The workflows find each other automatically

Each workflow works out the n8n base URL from `$execution.resumeUrl`, so there are no URLs to paste. This needs all 6 workflows on the same n8n instance, with `WEBHOOK_URL` set correctly if n8n runs behind a proxy or tunnel.

## Live demo script

1. Reset: `POST /webhook/incidents-reset`
2. Break the test service: `POST /webhook/test-service-toggle` with `{"state":"down"}`
3. Within about 90 seconds you get a GitHub issue and a Slack alert with the AI analysis. Open `/webhook/status` to see the incident.
4. Leave it for a minute: `GET /webhook/incidents` shows `failure_count` going up on ONE incident (grouping).
5. Do not press Acknowledge: after 10 minutes the next engineer is paged in the thread.
6. In the thread: `@IncidentBot summarise incident #1` and `@IncidentBot what changed before the outage?`
7. Press Acknowledge, then Approve.
8. Fix the service: `POST /webhook/test-service-toggle` with `{"state":"up"}`. The issue closes, Slack shows resolved, and the post-mortem Google Doc is created.
9. Show `/webhook/ai-cost` for the AI cost per incident.

To show the critical guardrail, skip step 7 on a critical incident: recovery keeps it open until someone acknowledges.

## What was changed when combining

- IR 1: services list points at IR 2's test service, and the send URL is worked out automatically. Logs now include the check results when a service has no log endpoint.
- IR 2: calls IR 3, IR 4 and IR 6. The AI runs only for new incidents, not every repeat failure. GitHub tickets get the scrubbed logs instead of the raw ones. Every incident keeps a timeline used by the post-mortem. A critical incident blocked from closing now closes as soon as it is acknowledged.
- IR 3: input changed to pass-through so IR 2 can call it directly. Scrubbing also catches Bearer tokens, JWTs, API keys, card numbers and phone numbers. If the AI fails or there are no logs, it still returns a safe default (severity high or medium). It also returns token counts for the cost report.
- IR 4: the two placeholder nodes now send Acknowledge and Approve back to IR 2.
- IR 5: switched from OpenAI to Gemini, so the project needs one AI key.
- IR 6: status page service names match IR 1.

## Fixes made during live testing (4 Dec)

- GitHub: Create Issue label format corrected (issues were not being created).
- IR 1 webhook alert node fixed (outside alerts from UptimeRobot/Grafana crashed).
- Internal calls between workflows now go to `http://localhost:5678` directly. Going through ngrok caused false "timeout" outages whenever the tunnel was slow. Slack still uses the ngrok URL.
- IR 3 uses the stable `gemini-2.5-flash` model with 3 automatic retries. The preview model kept returning "Service unavailable".
- IR 4 escalation now asks IR 2 after 10 minutes whether the incident is still unacknowledged. The old stop link pointed at the wrong execution, so Acknowledge did not stop the escalation.
- Error Workflow set to IR 1 on IR 2 to IR 6, so any crash becomes an incident.

## Known limits

- Incident IDs restart at 1 after `/incidents-reset`, so reset IR 6's history too (deactivate and reactivate it) before a clean demo.
- Approve is recorded and shown, but no automatic fix runs. That matches the brief: the AI never runs fixes, and an engineer acts after approving.
- IR 2 keeps incidents in n8n's workflow memory. If two outside alerts arrive in the same second, one can overwrite the other. IR 1's own checks are sent one at a time, so this only affects simultaneous webhook or error alerts. Moving the store to an n8n Data Table would remove it.
- n8n and ngrok must both be running for the Slack buttons and the bot to work.
