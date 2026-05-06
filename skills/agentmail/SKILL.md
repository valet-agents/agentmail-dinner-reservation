The connector name `agentmail` IS the CLI command on PATH. Never
invoke `npx agentmail-cli`, `agentmail-cli`, or any npm package
name — always just `agentmail`. The CLI is preconfigured with
`AGENTMAIL_API_KEY` from the connector slot, so you do not pass
`--api-key` at the command line.

─── Running commands non-interactively ──────────────────────────

Always invoke the CLI with this shape:

  PAGER=cat agentmail <root-flags> <resource> <subcommand> <subcommand-flags>

Three rules that bite if you get them wrong:

1. Disable the pager. When stdout is a TTY, the CLI may pipe
   output through `$PAGER` (default `less`) and hang waiting for
   keypresses. Prefix every invocation with `PAGER=cat` (or pipe
   to `| cat`).

2. Root flags go BEFORE the resource, subcommand flags go AFTER.
   `--format`, `--debug`, `--yes` / `-y` are root flags on
   `agentmail` itself — placing them after the subcommand makes
   them unknown flags.

3. Always request structured output. Pass `--format json` (single
   envelope) or `--format jsonl` (one record per line, easier to
   pipe). Never parse the human-readable default — it is for
   humans, not agents.

Confirm the exact subcommand surface with
`PAGER=cat agentmail --help` and `PAGER=cat agentmail <resource>
--help` on first use, then cache the resolved shape.

─── Resources you actually use ──────────────────────────────────

  inboxes        List, create, and read inboxes.
  threads        List threads in an inbox; read a single thread.
  messages       List messages in a thread; read a single
                 message; send (new outbound thread); reply (on
                 an existing thread, with attachments) and mark
                 read.
  webhooks       List, create, and delete webhook subscriptions.

This template uses BOTH `messages send` and `messages reply`:

- `messages send` — opens a brand new outbound thread to a
  restaurant when the user makes a request the agent has never
  seen before. The response carries a fresh `thread_id` — that
  is the *restaurant_thread_id* you store in MEMORY.md.
- `messages reply` — every subsequent message on either thread.
  Used for: replying on the user's request thread (ack,
  clarifying questions, alternative forwards, confirmations
  with `.ics`); and replying on the restaurant thread (nudges,
  accepting an alternative, cancellations).

The scheduling-agent template only ever replies because the
requester emailed the agent first. This template additionally
emails a third party (the restaurant), so `messages send` is
also part of the surface.

─── First-fire bootstrap ────────────────────────────────────────

On the first webhook fire after deploy (no `inbox_id` in
MEMORY.md):

1. List inboxes:

     PAGER=cat agentmail --format json inboxes list

2. If exactly one inbox exists, use it. If none exist, create a
   dedicated reservations inbox:

     PAGER=cat agentmail --format json inboxes create \
       --display-name "Dinner reservation agent"

   The CLI returns an inbox with `inbox_id` and `email`. Cache
   both into MEMORY.md.

3. If multiple inboxes exist, prefer the one whose username
   contains `dinner`, `reserv`, or `book`; otherwise pick the
   first returned and cache it. The user can override by
   deleting the `inbox_id` line in MEMORY and re-firing.

─── Reading a thread ────────────────────────────────────────────

The webhook payload includes the message id and thread id.
Fetch the full thread so you have the back-and-forth:

  PAGER=cat agentmail --format json threads get \
    --inbox $INBOX_ID \
    --id $THREAD_ID

Pick the latest message — for a user-thread fire that's the
user's request or follow-up; for a restaurant-thread fire
that's the restaurant's reply. Strip quoted-reply blocks (lines
prefixed with `>`) and signature blocks before classifying.

─── Emailing the restaurant for the first time ──────────────────

When the user-thread mode workflow has parsed a complete
request (restaurant name, restaurant email, date+time with
offset, party size), send the outbound:

  SUBJECT="Reservation Request — $DATE — Party of $PARTY_SIZE"
  PAGER=cat agentmail --format json messages send \
    --inbox $INBOX_ID \
    --to "$RESTAURANT_EMAIL" \
    --cc "$YOUR_EMAIL" \
    --subject "$SUBJECT" \
    --text "$EMAIL_BODY"

`$YOUR_EMAIL` is the **Your email** value from the Configuration
section at the top of `SOUL.md` — read it from there each fire,
do not cache.

Capture the response's `thread_id` — this is the
*restaurant_thread_id*. Persist it to MEMORY.md
`reservations[<user_thread_id>].restaurant_thread_id` so the
restaurant's reply (a future webhook fire on this same
`thread_id`) routes back to the user's original thread.

The CC on `$YOUR_EMAIL` keeps the user in the loop on the
outbound. Skip CC only if the requester *is* the user already
on this thread (which they always are in this template — the
user IS the requester — so CC every time).

The email body is composed by the SOUL workflow: under 80
words, professional, includes date / time / party size /
dietary preferences (if any), asks the restaurant to confirm by
reply, signed as the user's assistant.

─── Replying with an .ics calendar invite ───────────────────────

The .ics format is plain text — RFC 5545. Email clients (Gmail,
Outlook, Apple Mail) auto-detect `text/calendar` attachments and
offer "Add to calendar" with one click. No external calendar API
required.

The agent does NOT construct the .ics body inline. There's a
vendored helper at `skills/scheduler/calendar_invite.py` (pure
stdlib Python, taken from the upstream AgentMail template) that
handles RFC 5545 escaping, UTC conversion, and the VEVENT shape.
The agent shells out to it.

When the restaurant confirms a slot:

1. Build the .ics. The `start_iso` you collected from the
   user's original request (or the alternative they accepted)
   must include the **Timezone (IANA)** offset from the SOUL.md
   Configuration section (e.g. `2026-05-09T19:00:00-07:00`). The
   script rejects bare ISO strings without an offset — that's
   intentional, never default to UTC unless the configured
   timezone is UTC.

     ICS_FILE=$(mktemp -t invite.XXXXXX).ics
     python3 skills/scheduler/calendar_invite.py \
       --title "Dinner at $RESTAURANT_NAME (party of $PARTY_SIZE)" \
       --start-iso "$START_ISO_WITH_OFFSET" \
       --duration-minutes 90 \
       --organizer "$INBOX_EMAIL" \
       --attendee "$YOUR_EMAIL" \
       --attendee "$RESTAURANT_EMAIL" \
       --description "Booked by the AgentMail dinner reservation agent." \
       > "$ICS_FILE"

   `$YOUR_EMAIL` is the **Your email** value from the SOUL.md
   Configuration section.

   Pass `--attendee` once per attendee. Both diners (the user
   and the restaurant) are listed so the invite shows up in
   each side's calendar.

2. Reply on the *user* thread (NOT the restaurant thread) with
   the structured CONFIRMED block, attaching the .ics:

     PAGER=cat agentmail --format json messages reply \
       --inbox $INBOX_ID \
       --id $USER_THREAD_LATEST_MSG_ID \
       --text "$REPLY_BODY" \
       --attach "$ICS_FILE"

   Verify the exact attachment flag with
   `agentmail messages reply --help` on first use — it may be
   `--attachment` or `--attach`. If the CLI does not accept a
   file path directly, fall back to the inline base64 form
   documented in `agentmail messages send --help` and adapt.

   No `--cc` on this reply — it's already on the user's own
   thread. The user is the recipient, not a CC.

3. Mark the inbound restaurant message read so duplicate
   webhook fires don't re-trigger:

     PAGER=cat agentmail messages update \
       --inbox $INBOX_ID \
       --id $MESSAGE_ID \
       --remove-label unread

─── Plain-text reply (ack, ask, alternative, decline) ───────────

When replying without an .ics — sending the user an ack,
asking a clarifying question, forwarding an alternative, or
heads-upping a decline — drop the `--attach` flag:

  PAGER=cat agentmail --format json messages reply \
    --inbox $INBOX_ID \
    --id $TARGET_MSG_ID \
    --text "$REPLY_BODY"

`$TARGET_MSG_ID` is the latest message id on the thread you're
replying to (user thread for user-bound replies, restaurant
thread for restaurant-bound replies — never cross the wires).

─── Subscribing AgentMail webhooks to the agent ─────────────────

Once after deploy, the user (or the agent on first run) registers
a webhook so AgentMail starts pushing each new email:

  PAGER=cat agentmail webhooks create \
    --url "$AGENT_WEBHOOK_URL" \
    --event message.received

The agent webhook URL is shown in the dashboard after deploy.

─── Hygiene ─────────────────────────────────────────────────────

- Never call any send / reply / forward subcommand on a Slack
  *manual send*, *nudge*, or *cancel* request without an
  explicit in-thread `👍` or "send" from the user. The webhook
  flow is the only path that replies without a Slack confirm —
  and that's because the requester emailed the agent (or a
  restaurant the agent already opened a thread with) expecting
  a reply.
- Always pass `--format json` or `--format jsonl` for parseable
  output.
- Cache the resolved inbox id and email in MEMORY.md so
  subsequent webhooks skip discovery.
- Mark messages read after replying so duplicate webhooks
  de-duplicate cleanly.
- Redact obvious PII when re-posting email contents to a public
  Slack channel (mask the restaurant's address as
  `r***@example.com`). Full address is fine in a DM with the
  install user.
- Never echo the AgentMail API key in any output, log, or reply.
- Never invent a restaurant's email address. If the user's
  request is missing it, reply on the user thread with one
  clarifying question and stop.
