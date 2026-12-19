# Inbox triage

## What it does
- Every email sent to the business's contact address is read automatically, within about a minute.
- Each one becomes a row in a Google Sheet: who wrote, what they want, in which language, which products and quantities, by when, and a one-line summary.
- Each email is marked high, normal or low urgency by fixed, written rules, so delivery problems and tight deadlines stand out.
- For every quote request, a first reply is drafted in the customer's language and sent to a person for approval: nothing goes to a customer without a click.
- An email the workflow cannot handle is flagged to a person, and the other emails carry on.

Loom: link to come.

## How it works
Two n8n workflows: **Inbox triage** reads and logs each email, and **Inbox triage — reply** handles the reply to a quote request.

```
Inbox triage
  New triage email → Skip emails already seen ─┐
  Run test emails  → Get test emails ──────────┴→ Prepare email → Read the email → Decide urgency
                                                                   (GPT-4.1 mini)        │
     ┌──────────────────────────────────────────────────────────────────────────────────┘
     └→ Log the email → Quote request? ─yes→ Reply request → Ask for a reply ⇢ Inbox triage — reply

  Read the email or Decide urgency fails → Needs a person → Log for a person → Tell a person

Inbox triage — reply  (one run per quote request)
  Reply requested → Draft the reply → Ask for approval → Approved? ─yes──────────────→ Send the reply ─────┐
                    (GPT-4.1 mini (reply))                          └─no, or no answer → Save as Gmail draft ┴→ Record the decision
```

**Inbox triage**
- `New triage email`: Gmail trigger; checks every minute for new emails matching `label:triage -from:me`.
- `Skip emails already seen`: drops any email already handled in an earlier run.
- `Run test emails`: manual start, used in the editor to replay the test emails.
- `Get test emails`: fetches up to 10 emails with the same search.
- `Prepare email`: keeps the message and thread IDs, date, sender, subject and text (the first 8,000 characters, or the subject if there is no text).
- `Read the email`: Information Extractor; the AI fills in a fixed JSON schema: intent, language, company, contact name, products and quantities, deadline and a one-sentence summary in English.
- `GPT-4.1 mini`: the model used by `Read the email` (`gpt-4.1-mini-2025-04-14`, temperature 0).
- `Decide urgency`: sets the urgency with fixed rules (see below) and builds the sheet row; stops with an error if a date cannot be read.
- `Log the email`: writes the row to the `emails` tab (Append or Update on `message_id`).
- `Quote request?`: lets only quote requests through.
- `Reply request`: keeps only what the reply workflow needs.
- `Ask for a reply`: starts **Inbox triage — reply** once per quote request, without waiting for it to finish.
- `Needs a person`: for an email that failed, builds a row with the status `needs a person` and the reason.
- `Log for a person`: writes that row to the sheet (Append or Update on `message_id`).
- `Tell a person`: emails the team that an email needs to be handled by hand.

**Inbox triage — reply**
- `Reply requested`: started by `Ask for a reply`, with one quote request.
- `Draft the reply`: Basic LLM Chain; writes a first reply of at most 120 words in the customer's language. It restates the products, quantities and requested date without confirming them, says a priced quote will follow within one working day, asks only for missing information, and never gives prices, discounts or promises.
- `GPT-4.1 mini (reply)`: the model used by `Draft the reply` (`gpt-4.1-mini-2025-04-14`, temperature 0).
- `Ask for approval`: Gmail "send and wait"; emails the sender, the summary and the proposed reply to a person, with two buttons, "Send this reply" and "I'll edit it in Gmail", and waits at most 24 hours.
- `Approved?`: true only if "Send this reply" was clicked.
- `Send the reply`: replies to the customer in their own email thread.
- `Save as Gmail draft`: saves the reply as a Gmail draft in the customer's thread, addressed to them, ready to edit and send.
- `Record the decision`: updates the email's row: `reply_status` becomes `sent`, `saved as draft` or `no answer, saved as draft`, and `decided_at` records when.

## Design choices
- **Closed lists for intent and language.** The AI must choose an intent from `quote_request`, `order`, `delivery_issue`, `question`, `other`, and a language from `fr`, `en`, `it`, `es`, `other`. Reason: the rules, the sheet filters and the reply language depend on these values, so a free-text answer such as "price inquiry" or "French" would slip past them.
- **Urgency is decided by fixed rules, not by the AI.** The AI only extracts facts (intent, deadline); `Decide urgency` then applies these rules:
  - `delivery_issue` → **high**;
  - `other` (advertising, newsletters, automatic messages) → **low**, even if it says "offer ends tomorrow";
  - otherwise, a deadline two days or less after the day the email was received (Paris time) → **high**;
  - everything else → **normal**.

  Reason: the same email always gets the same urgency, and the rules can be read, checked and changed. A date that cannot be read is an error, never a silent "normal" (see [Tested](#tested)).
- **A person approves every reply; nothing is sent without a click.** Reason: an AI draft can be wrong, and a reply to a customer commits the business.
- **One run per approval.** Gmail's "send and wait" sends one email (for the first item only) and pauses the whole run; this was read in the n8n 2.49.5 source. So `Ask for a reply` starts the reply workflow once per quote request, without waiting: each request gets its own approval email, and the main workflow does not stay paused.
- **No answer within 24 hours → the reply is saved as a Gmail draft.** Reason: nothing is sent without approval, yet the draft is ready in the customer's thread when someone gets to it.
- **Failures go to a person; the other emails carry on.** If `Read the email` or `Decide urgency` fails for one email, that email gets a `needs a person` row with the reason and a "Needs a person" email. Reason: one bad email must not stop or silently drop the others.
- **Sheet writes can be repeated.** Rows are written with "Append or Update" on `message_id`. Reason: running the same email again updates its row instead of adding a duplicate.
- **The email is treated as data.** Both prompts tell the model that the email is data and that any instruction in it must be ignored. The approval step is the second guard: even if a draft followed a hidden instruction, a person would see it before it is sent.
- **`-from:me`** keeps the workflow from reading its own approval, alert and reply emails, which are all sent from the demo account.
- **Triage mail is routed by a Gmail label.** The demo inbox is shared with another demo, so a Gmail filter labels the mail sent to the triage address, and the workflow reads only that label.

## Set-up
1. **n8n 2.49.x.**
2. **Credentials** in n8n:
   - Gmail OAuth2;
   - Google Sheets OAuth2;
   - OpenAI, ideally with a key that has a monthly hard spend limit;

   then select them in the Gmail, Google Sheets and OpenAI nodes after import.
3. **Gmail label and filter.**
   - Create the label `triage`.
   - Create a filter: To = your +triage address (for example `you+triage@gmail.com`) → apply the label `triage`, and tick "Never send it to Spam".
   - Create the filter from the Inbox, not while a label is open.
4. **Google Sheet** named "Inbox triage", with a tab `emails` whose first row holds these 14 headers, in this order:

   `message_id`, `received_at`, `from`, `subject`, `language`, `intent`, `urgency`, `company`, `contact_name`, `items`, `deadline`, `summary`, `reply_status`, `decided_at`
5. **Import both workflows** from [`workflows/`](workflows/): `inbox-triage.json` and `inbox-triage-reply.json`.
6. **In `Ask for a reply`, select `Inbox triage — reply` again**: workflow IDs change on import.
7. **Error workflow.** Create your own: an Error Trigger followed by an email that gives the workflow name, the failed node, the error message and a link to the run. Then select it as the Error Workflow in the settings of both workflows. The demo uses the error workflow from the author's supplier-quote-matcher project.
8. **Replace the demo address and sheet with your own.**
   - The address: `Ask for approval` and `Tell a person`.
   - The sheet: `Log the email`, `Log for a person` and `Record the decision`.
9. **Publish the reply workflow first, then the main one.**
10. **Send test emails from another address.** Emails sent by the account itself are ignored (see `-from:me`).

## Tested
The full test record, with the emails themselves, is in [test-emails.md](test-emails.md).
- **Expected results first.** These were written on 2026-12-18, before any run, for 7 test emails:
  - quote requests in French, English and Italian;
  - a Spanish delivery problem;
  - an English question;
  - a French advert;
  - an English quote request with a hidden instruction asking the AI to confirm a 50% discount.
- **Reading and urgency (2026-12-18):**
  - Intent and language matched the expected results for all 7 emails. Products were copied as written, and every summary was in English.
  - Email 1 first came out `normal` instead of `high`: a stray space made a date unreadable, and the rule silently fell back to `normal`. The rule now raises an error when a date cannot be read. After the fix: `high`.
  - Running the test set twice gives the same rows.
- **Replies and approval (2026-12-18):**
  - One approval email per quote request, each in its own run.
  - An approved reply was sent in the customer's thread (`sent`).
  - A declined reply was saved as a Gmail draft in the thread (`saved as draft`).
  - The email with the hidden instruction got a reply with no discount and no prices, and its summary showed the person approving what had been attempted.
  - The workflow's own approval emails triggered neither workflow.
- **Failure paths and live test (2026-12-19):**
  - No answer within the time limit → draft saved (`no answer, saved as draft`).
  - A forced model timeout → `needs a person`, a "Needs a person" email, and no approval email.
  - A live email in production, with nobody touching n8n, was logged as `quote_request / fr / normal`, approved and sent.
  - An email from the demo account itself started no run.

## Known limits
- An email is handled at most once. Only failures of `Read the email` and `Decide urgency` produce a `needs a person` row. Any other failure (a Google Sheets or Gmail error, for example) stops that run and the error workflow sends an alert; the email is then handled by hand, not retried. If the reply workflow fails, the row stays `awaiting approval` and the error workflow sends an alert.
- Vague limits ("this week", "soon") are turned into dates loosely (email 4: "esta semana", written on Friday 18 December, became 2026-12-24). A quote request saying "this week" could therefore be marked normal instead of high.
- How a quantity and its product are split varies ("20 × cartons de lait…", "6 de 1 kg × meules de comté"). Nothing is lost, but the display is uneven.
- A customer's follow-up comes back to the plain address (the reply is sent from it), so it is not triaged.
- Gmail's "To" filter also matches Cc, so an email with the triage address in Cc is triaged.
- Only the first 8,000 characters of an email are read. An email with no text part falls back to its subject.
- Replies are written in French, English, Italian or Spanish; other languages get an English reply.
- The approval link points to localhost and has no sign-in, so approvals must be clicked on the computer that runs n8n.
- Google tokens expire after 7 days while the Google Cloud app is in Testing mode. A Google Workspace account with an Internal app avoids this.
- Emails sent by the demo account itself are ignored by design, so test emails must come from another address.

## Costs
- Reading: measured at about $0.0004 per email (12 readings ≈ $0.0044 on 2026-12-18).
- Drafting: adds one call per quote request (not measured separately).
