This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

Ported from the upstream [AgentMail Dinner Reservation Agent](https://github.com/agentmail-to/agentmail-dinner-reservation) (MIT). Same product idea — a concierge that emails restaurants on your behalf and routes their reply back to you — re-architected on top of the Valet platform: webhooks instead of polling, MEMORY.md instead of `reservations.json` on disk, Slack as the operator console, the API key collected via a connector slot at deploy, and everything else (your email, timezone, default party size) edited in `SOUL.md` before deploy.

The novel piece this template demonstrates: **two parallel email conversations per reservation**, routed by thread id. The user's request thread and the restaurant's outbound thread are linked in MEMORY.md `reservations` (`user_thread_id ↔ restaurant_thread_id`). The webhook channel decides which thread an inbound message belongs to before any tool call.

## Setup

### Connectors

- **agentmail**: The AgentMail CLI, preconfigured via the connector's `slot_descriptions.AGENTMAIL_API_KEY`. The connector name `agentmail` IS the CLI command on PATH — invoke it as `agentmail`, never as `npx agentmail-cli` or any npm package name. The agent uses both `agentmail messages send` (to open a fresh outbound thread to the restaurant on a new request) and `agentmail messages reply` (for every subsequent message on either thread). See `skills/agentmail/SKILL.md` for invocation patterns.

| Slot | Description |
|------|-------------|
| `AGENTMAIL_API_KEY` | API key minted at agentmail.to (Settings → API Keys). Pasted during the deploy flow. |

The `.ics` body is built by `skills/scheduler/calendar_invite.py` — a stdlib-only Python helper vendored verbatim from the AgentMail upstream and reused across the dinner-reservation and scheduling-agent templates. It runs as `python3 skills/scheduler/calendar_invite.py --title ... --start-iso ... > /tmp/invite.ics`, rejects bare ISO strings without a timezone offset, and writes RFC 5545 to stdout. Requires `python3` on the agent runtime — no `pip install` needed.

### Channels

- **slack** (slack): The agent's per-agent Slack bot — your console for active reservations. Listens for @mentions and replies in-thread. Three modes: status questions ("what's pending?", "anything booked for tonight?"), nudges ("nudge the Acme thread"), and cancels ("cancel the Acme reservation"). Nudges and cancels require an explicit two-step confirm. Slack writes use the auto-injected outbound Slack connector.
- **webhook** (webhook): The generic webhook channel. AgentMail pushes each `message.received` event to the agent's webhook URL. The webhook channel does the user-vs-restaurant routing (by thread id, then by sender), then hands off to the matching SOUL workflow. See `channels/webhook.md`.

### Secrets

- **AGENTMAIL_API_KEY** — the only secret. Collected at deploy time via the `agentmail` connector's `slot_descriptions.AGENTMAIL_API_KEY` entry in `valet.yaml`. Sourced from the AgentMail dashboard at agentmail.to.

The Slack bot is provisioned via OAuth in the dashboard, so no other secrets are required. Per-user values (your email, timezone, default party size) are NOT secrets — they live in the Configuration section at the top of `SOUL.md` and are edited before deploy.

### External Setup

1. Sign up for AgentMail at agentmail.to, mint an API key (Settings → API Keys), and paste it into the `AGENTMAIL_API_KEY` slot during deploy. The agent creates its own dedicated reservations inbox the first time the webhook fires — you don't need to create one upfront.
2. **Open `SOUL.md` and edit the Configuration section at the top** — your email, timezone, and default party size. Each user-editable value is marked `<EDIT — ...>` so it's impossible to miss. Save before clicking deploy. The agent reads these values on every fire.
3. Install the agent's Slack bot from the dashboard. Invite it to one channel where you want a window into your active reservations. Status questions, nudges, and cancels all happen via @mention in that channel.
4. After deploy, copy the agent's webhook URL from the dashboard, then run this once from your terminal (with your AgentMail API key in the environment):

   ```sh
   PAGER=cat agentmail webhooks create \
     --url "<agent-webhook-url>" \
     --event message.received
   ```

   AgentMail starts pushing each new email to the agent in real time. Test by sending an email to the agent's inbox address (you'll see it printed in the agent's first run log, or via `agentmail inboxes list`).

## Customizing

- **Default reservation duration**: SOUL Phase 4 (Mode B confirm) builds the `.ics` with `--duration-minutes 90`. Change it in the SOUL workflow if your dinners run longer or shorter.
- **Restaurant email tone**: edit the *Phase 4: Email the restaurant* section of `SOUL.md` to reset the default voice ("under 80 words, professional, signs as the user's assistant"). Drop the word cap to 60 for a tighter voice; raise it for more conversational requests.
- **Strict-or-loose alternative handling**: SOUL says the agent never auto-confirms an alternative — it always forwards to the user and waits for explicit yes. If you want the agent to auto-accept alternatives within ±30 minutes of the original ask (e.g. user said 7pm, restaurant offers 7:30), edit the *`alternative` — forward to user* section of SOUL Mode B Phase 4.
- **Tighten or loosen the OOO regex**: the *Quick Filter* in `channels/webhook.md` ignores out-of-office bounces. Add patterns for languages or templates your inbox sees regularly.
- **Pin a specific inbox**: if your AgentMail account already has multiple inboxes and you don't want auto-creation, set the `INBOX_ID` env var on the agent (or pre-populate MEMORY.md `inbox_id`). The first-fire bootstrap in `skills/agentmail/SKILL.md` will skip discovery.
- **Drop Slack entirely**: this template defaults to a Slack-as-console UX. If you want a purely email-driven agent (no Slack at all), remove the `slack` channel from `valet.yaml`, drop `channels/slack.md`, and trim the *Interactive Workflow* section from `SOUL.md`. The webhook flow runs unchanged.
- **Restaurant lookup (out of scope by default)**: the agent refuses to invent a restaurant's email and asks the user to supply it. If you want to add web-lookup (Resy / OpenTable / Eater), pair the agent with the `parallel-search-mcp` connector and add a *Phase 3.5: Look up the restaurant email* step to SOUL Mode A. Keep the guardrail: never email an address the agent isn't sure of.
