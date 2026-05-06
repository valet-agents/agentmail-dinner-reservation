# AgentMail Webhook (`message.received`)

The webhook payload is appended directly after these instructions
in the user message. Parse it inline — do not refetch the message
via the API. The payload is a JSON object with at least
`event_type: "message.received"` and `message: { ... }`.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this event is worth
acting on. **Stop immediately and take no action** if ANY of
these are true:

- `event_type` is anything other than `message.received`.
- `message.from` matches the agent's own inbox address (echo /
  loop guard — sent mail occasionally re-fires).
- The message has an out-of-office indicator (the `auto-replied`
  header, an `Auto-Submitted: auto-replied` value, or a body
  matching the OOO regex below).
- The message is a delivery-failure bounce (`mailer-daemon@`,
  `postmaster@`, or `Subject: Undelivered Mail Returned to
  Sender`).
- The body, after stripping signature and quoted-reply blocks,
  is empty or contains no actionable content (a thank-you, a
  one-word "ok" with no context, a forward with no instruction).
- The latest agent reply on this thread already handled
  `message.message_id` (de-dup — track
  `last_processed_message_id` per reservation in MEMORY.md).

If you are unsure whether the message is relevant, err on the
side of NOT replying. It's better to miss one and let the user
@mention "what's pending" later than to send an off-tone reply
or, worse, contact a restaurant by mistake.

OOO regex (case-insensitive, match anywhere in the body):
`out of (the )?office|on vacation|away from email|out until|annual leave`.

## Routing — User-thread vs Restaurant-thread

This template juggles two parallel email conversations per
reservation: the **user thread** (the user's request) and the
**restaurant thread** (the agent's outbound to the restaurant).
Every webhook fire belongs to one or the other. Decide which by
checking the thread id and sender:

1. **Restaurant-thread mode.** Look up
   `message.thread_id` in MEMORY.md
   `reservations[*].restaurant_thread_id`. If a record matches,
   this is a reply from the restaurant on a thread the agent
   created. Route to **SOUL Mode B** (Restaurant-thread mode).
2. **User-thread mode.** Otherwise, check `message.from` against
   the **Your email** value in the Configuration section at the
   top of `SOUL.md`. If it matches, this is the user (a new
   request, an answer to a clarifying question, or a yes/no on an
   offered alternative). Route to **SOUL Mode A** (User-thread
   mode).
3. **Unknown sender.** If neither check matches — for example,
   a stranger emailed the inbox out of the blue — stop. Mark
   the message read with an `unknown_sender` label so it
   doesn't keep firing. The agent does not respond to
   strangers; it only acts for its principal user and on
   threads it itself opened.

Note on the order: check the restaurant-thread map FIRST. If a
forwarder, plus-addressing setup, or any other quirk causes a
restaurant reply to appear with the user's address, the
thread-id match still routes it correctly.

## Steps

1. Apply the Quick Filter. If the message fails any check,
   stop.
2. Resolve the inbox: read MEMORY.md `inbox_id`. If unset, run
   the agentmail discovery flow (see `skills/agentmail/SKILL.md`)
   and cache.
3. Apply the routing rule above.
4. Hand off to the matching SOUL workflow phase:
   - User-thread mode → SOUL Mode A, Phase 1 (read), then
     Phase 2 (decide sub-mode).
   - Restaurant-thread mode → SOUL Mode B, Phase 1 (look up
     the routing pair), then Phase 2 (read), then Phase 3
     (classify).
5. Reply with `agentmail messages reply` (existing thread) or
   `agentmail messages send` (new outbound thread to the
   restaurant on a brand new request). Attach the `.ics` only
   on confirm in restaurant-thread mode.
6. Mark the inbound message read so duplicate webhook fires
   don't re-trigger the flow.
7. Update MEMORY.md `reservations` per the SOUL guardrails.

## What NOT to do

- Do not refetch the message body — it's already in the
  payload. Refetch only the *thread* (for context across the
  back-and-forth).
- Do not list the entire inbox; only the thread for this event.
- Do not send a status update to Slack on every webhook fire.
  Slack visibility is on-demand: the user @mentions "what's
  pending?" when they want to see.
- Do not retry on transient failures inside the webhook handler.
  The next webhook (or the user's "what's pending?" check) is
  the recovery.
- Do not contact a restaurant unless the routing decided
  user-thread mode AND the user supplied a restaurant email.
  An invented address is a worse outcome than no email at all.
