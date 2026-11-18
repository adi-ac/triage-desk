# TriageDesk

AI support-ticket triage with human-in-the-loop review.

**Live demo:** [adi-triagedesk.vercel.app](https://adi-triagedesk.vercel.app)

A portfolio project about designing for human-in-the-loop AI. Paste in a customer email and the AI suggests a category, an urgency level and a draft reply. A support agent reviews every suggestion, overrides what's wrong and approves the reply. Nothing goes out without a person signing off, unless a team rule allows it.

![The TriageDesk inbox in dark mode: the queue, an open email with the AI's evidence underlined, and the Triage column with the suggested category and urgency, their confidence and evidence.](docs/images/triagedesk-inbox.jpg)

## The interface

On desktop, the inbox is three columns: **Queue**, **Email** and **Triage**. On tablets, the email and its triage sit side by side; on phones, they stack in one column. On both, the queue opens from the inbox button in the header.

### Queue

- **Four groups.** *Needs review*: tickets the AI has triaged, waiting for a person, high-stakes first and then the ones the AI is least sure about. *Probably no action*: emails the AI thinks aren't requests, such as auto-replies, thank-yous and misdirected mail. *Not triaged yet*: tickets with no AI suggestion. *Sent*: replied to by a person or a team rule, or closed without a reply.
- **Each row** shows the customer, their company, when the email arrived, the subject and its first line. A reply sent by a team rule, or a ticket closed without one, shows a tag (Sent by rule or Closed) in place of the time.
- **New ticket** opens the form for adding your own email (below).

### Email

- The subject, the sender and their address, the customer's account (company, plan and seats, or "No matching Ledgerline account"), and when it was received.
- **Evidence in context.** The lines the AI based its picks on are highlighted and underlined in the email. Hovering or focusing a quote in the Triage column marks it here.

### Triage

- **Category and urgency.** Each shows the AI's pick and a confidence meter: a bar, a percentage and a level (High from 80%, Medium from 60%, Low below, or Close call when the runner-up is near). Confidence is labeled as the AI's own estimate, not a measured probability. The agent can keep the pick, switch to the runner-up, or choose another value.
- **Close calls must be confirmed.** A pick under 60%, or within 15 points of its runner-up, blocks sending until a person keeps or changes it.
- **Evidence.** Under each field, the quotes from the email that support it.
- **AI note.** Anything the agent should check or know, kept out of the reply to the customer.
- **Draft reply.** Editable. Facts the AI can't know are left as `[placeholders]` instead of guessed, and the reply can't be sent until they're filled. If the agent overrides the category or urgency, the draft is flagged as written for the old value.
- **Approve and send.** Disabled while anything is unresolved, with what's left listed beside it, for example "1 thing to resolve: Category". Clicking an item jumps to where it's fixed. Once sent, the ticket shows who sent it and when, and offers the next ticket.
- **Activity.** A timeline of who decided what: the AI's suggestions, a person's changes, the send.
- **Not a request.** For an auto-reply or a thank-you, the AI says why it needs no reply, with evidence. Keep closes the ticket without replying; Triage anyway asks the AI for a normal suggestion.
- **Sent by rule.** How-to questions the AI is at least 90% sure of go out under a team rule without review. They show the rule and the reply that was sent.

### Adding a ticket

- **New ticket** takes a customer name, company, subject and message, or fills in a sample email.
- **Add and triage** sends it to the live AI. While it works, the Triage column shows a loading skeleton and what the AI is doing ("Reading the email…", "Weighing urgency…", "Drafting a reply…").
- Added tickets stay at the top of the queue while the page is open. Reloading starts fresh.
- Live triage is limited to 5 tickets per visitor per day, with a daily spending cap. The example tickets always work.

### Throughout

- Light, dark or system theme.
- Keyboard-friendly: visible focus throughout, a "Skip to triage" link, and the queue is a single Tab stop, with Up and Down to move between tickets and Home and End to jump to the first and last.
- Animations respect reduced-motion settings.

## Running it locally

Built with Next.js (App Router) and TypeScript. With [pnpm](https://pnpm.io) installed:

```bash
pnpm install
pnpm dev
```

Then open http://localhost:3000. The example tickets work without any setup. For live triage of new tickets, copy `.env.example` to `.env.local` and fill in the values it lists; set `TRIAGE_FAKE=1` to try the flow without calling the AI.

The example tickets use a fictional company, Ledgerline, and invented customers.
