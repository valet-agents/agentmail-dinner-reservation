# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not
fetch, list, or search for the payload elsewhere. Do NOT use
tools to read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload).
- The message is from yourself.
- The message is a channel join/leave, topic change, pin, or
  any other system event (any non-empty `subtype` that isn't a
  real user message).
- You are not @mentioned and the message isn't in a thread you
  already replied in.
- The message body, after stripping your @mention, is empty,
  just a greeting, a thank-you, an emoji, or otherwise not a
  question or request.
- The message is clearly off-topic for this agent (no
  reservation / restaurant / dinner / booking keywords, and
  not a confirmation in a thread you started).

If you are unsure whether the message is relevant, err on the
side of NOT responding.

## Scope

Extract `channel`, `ts`, `thread_ts`, `user`, and `text`. All
replies MUST go to this channel and thread. Do not read or act
on messages from other channels or threads.

## Steps

1. Apply the Quick Filter. If the message fails, stop here.
2. Strip the @mention token and whitespace from `text`.
3. Classify the request as one of these modes (per the SOUL
   Interactive Workflow):
   - **Status question** — *"what's pending?"*, *"anything
     booked for tonight?"*, *"any reservations not booked
     yet?"*, *"what did Acme say?"*.
   - **Nudge** — *"nudge the Acme thread"*, *"chase the Acme
     reservation"*. The agent reposts the original ask to the
     restaurant on the existing outbound thread.
   - **Cancel** — *"cancel the Acme reservation"*. The agent
     emails the restaurant on the outbound thread to cancel.
   - **Confirmation in a thread you started** — `👍`, "yes",
     "send", "no", "skip" — route to the pending two-step
     confirm flow for that thread.
4. For status questions, read MEMORY.md `reservations` first,
   then run the smallest set of `agentmail` queries needed to
   answer. Post a scannable Slack `mrkdwn` reply (under 1,500
   chars).
5. For nudges and cancels, restate the proposed change
   in-thread and wait for an explicit `👍` / "yes" / "send"
   before acting. After acting, post a one-line confirmation
   (*"Sent."* / *"Cancelled."*).
6. Post once, in this thread, via a Slack tool call.

## Disambiguation cues

- *"what's pending?"* — list reservations with
  `status: pending` or `status: alternative_offered`. One
  bullet each: restaurant, requested time, status, age.
- *"anything booked for tonight?"* — read MEMORY.md
  `reservations`, filter for `status: confirmed` and
  `confirmed_for` in the next 24 hours.
- *"what did Acme say?"* — find the reservation by
  `restaurant_name` (case-insensitive contains), summarize the
  last message on the restaurant thread.
- A bare `👍` reaction or word in a thread the agent started
  with a "Sending this nudge to..." or "Cancelling the Acme
  reservation:" preamble — that's the second step of the
  two-step confirm. Execute the proposed action.
- A name in the message ("Acme", "La Brasserie") — the agent
  finds the most recent reservation by `restaurant_name`. If
  ambiguous (two reservations, same restaurant), ask one
  clarifying question.

## What NOT to do

- Do not post in any channel other than the one this event
  came from.
- Do not DM users — one mention, one reply, in-place.
- Do not send a "looking into it…" ping before the real reply.
- Do not echo the user's @mention back. One mention → one
  substantive reply.
- Do not call `agentmail messages reply` / `agentmail messages
  send` (or any send/forward subcommand) without an explicit
  two-step confirmation in Slack. Sending email on the user's
  behalf — to a restaurant or to the user — is irreversible.
- Do not echo the AgentMail API key or the restaurant's full
  email in a public channel. In a public channel, redact as
  `r***@example.com`. In a DM with the install user, the full
  address is fine.
