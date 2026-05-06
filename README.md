<p align="center">
  <img src="https://agentmail.to/favicon.ico" alt="AgentMail" height="64" />
</p>

# AgentMail Dinner Reservation

Email the agent your dinner request. It emails the restaurant, handles confirm/alternative/decline, and on confirm attaches an .ics calendar invite for one-click add.

## Prerequisites
- An [AgentMail](https://agentmail.to) account (mint an API key in the dashboard — you'll paste it into the `AGENTMAIL_API_KEY` slot during deploy)
- A Slack workspace where you can install the agent's bot and invite it to one channel
- The ability to subscribe an AgentMail webhook to a public URL (the agent's webhook URL is provisioned automatically — you'll paste it into one CLI command after deploy)
- **Edit the Configuration section at the top of `SOUL.md` before clicking deploy** — your email, timezone, and default party size. The placeholders (`<EDIT — ...>`) make it obvious what to replace. Save the file before deploy.

<table>
  <tr>
    <td><strong>CHANNELS</strong></td>
    <td><code>slack</code> · <code>webhook</code></td>
  </tr>
  <tr>
    <td><strong>CONNECTORS</strong></td>
    <td><code>agentmail</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br />
      <a href="https://valet.dev/deploy?from=github.com/valet-agents/agentmail-dinner-reservation">
        <img src="https://raw.githubusercontent.com/valet-agents/agentmail-dinner-reservation/main/.github/deploy-button.svg" alt="Deploy Agent →" height="40" />
      </a>
      <br /><br />
    </td>
  </tr>
</table>

## How it works

1. You email the agent's dedicated AgentMail inbox a request like *"book La Brasserie for Friday at 7pm, party of 4, their email is reservations@labrasserie.com"*.
2. The agent extracts the structured details and emails the restaurant on a fresh outbound thread, with you CC'd. It stores the routing pair (your thread ↔ the restaurant's thread) in MEMORY.md.
3. When the restaurant replies, the agent classifies the reply as **confirm**, **alternative**, or **decline**, and routes the verdict back to your original thread.
4. On confirm, an `.ics` calendar invite is attached. Gmail, Outlook, and Apple Mail auto-detect it and surface a one-click "Add to calendar" for both diners. No Google Calendar OAuth required.
5. Anytime, @mention the agent's Slack bot to ask what's pending, what's booked for tonight, or to nudge a slow restaurant.

## Credits

Ported from the original [AgentMail Dinner Reservation Agent](https://github.com/agentmail-to/agentmail-dinner-reservation) template by AgentMail. MIT-licensed. The vendored `skills/scheduler/calendar_invite.py` is reused from the [AgentMail Scheduling Agent](https://github.com/agentmail-to/agentmail-scheduling-agent) (also MIT) — same `.ics` builder, same CLI.
