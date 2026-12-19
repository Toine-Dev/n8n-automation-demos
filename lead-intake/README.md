# Lead intake

## What it does
- Restaurants, cafés, bakeries, hotels, shops and caterers ask to open a trade account through a web form.
- Each request is checked against the business's own website: does the site really describe the kind of business stated in the form?
- Each lead is scored hot, warm or cold by fixed, written rules: type of business, delivery area, expected monthly spend, and what the website shows.
- Every lead is saved in Airtable with its score and the reasons for it. Colleagues from the same business are grouped by their email domain.
- Sales get an email for every hot lead, with the evidence from the website.
- A website that cannot be read never blocks a lead: the lead is still saved, with the reason.
- A lead the workflow cannot score is saved for a person and flagged to them by email.
- Nothing is ever sent to the lead.

Loom: link to come.

## How it works
One n8n workflow, **Lead intake**.

```
Trade account form → Form to lead → Check the address → Website to read?
   ┌─────────────────────────────────────────────────────────┘
   ├─true──→ Fetch the website ─success→ Page to text ─────┐
   │                           └─error──→ Website not read ┤
   └─false (no address, or refused) ───────────────────────┤
Run test leads → Test leads ───────────────────────────────┴→ Prepare lead → Read the website → Check and score
                                                                             (GPT-4.1 mini)            │
   ┌───────────────────────────────────────────────────────────────────────────────────────────────────┘
   └→ Save the lead → Hot lead? ─true→ Tell sales

Read the website or Check and score fails → Needs a person → Save for a person → Tell a person
```

- `Trade account form`: the public form at `/form/trade-account`. Fields: name, work email, business name, website, type of business (drop-down), postcode, expected monthly spend (drop-down), and a free message.
- `Form to lead`: maps the form's labels to the lead fields used in the rest of the workflow and records the submission time in UTC.
- `Check the address`: decides whether the website address may be fetched. Only public http(s) addresses pass (see [Design choices](#design-choices)). For any other address it records the reason.
- `Website to read?`: true if `Check the address` produced an address to fetch.
- `Fetch the website`: HTTP request for the homepage, with a 10-second time limit and at most 3 redirects. Failures go to its error output.
- `Page to text`: turns the page's HTML into plain text (drops scripts, styles, comments and tags, decodes common entities) and keeps the first 6,000 characters.
- `Website not read`: the fetch failed. It keeps the lead with no page text and records the reason, for example `could not be fetched (getaddrinfo ENOTFOUND …)`.
- `Run test leads`: manual start, used in the editor to replay the test leads.
- `Test leads`: the 7 test leads, each with the website text saved in advance.
- `Prepare lead`: one clean shape for both entry points. It trims the values, lower-cases the email, removes spaces from the postcode and caps the page text at 6,000 characters. It sets `domain` from the email address, left empty for free email providers. It stops with an error if the email address has no domain.
- `Read the website`: Information Extractor. The AI fills a fixed JSON schema with four fields:
  - `site_type_seen`: one of Restaurant, Café, Bakery, Hotel, Shop, Caterer, Other, Unclear;
  - `site_confirms`: `yes`, `no` or `unclear`;
  - `evidence`: a quote of at most 12 words copied from the page;
  - `site_summary`: one or two sentences in English.
- `GPT-4.1 mini`: the model used by `Read the website` (`gpt-4.1-mini-2025-04-14`, temperature 0, 60-second time limit, 2 retries).
- `Check and score`: checks that the AI's quote is really on the page, then scores the lead with fixed rules (see below) and builds the Airtable record. It stops with an error on any unknown type, spend or postcode.
- `Save the lead`: writes the record to the `Leads` table (create or update, matched on `email`).
- `Hot lead?`: lets only hot leads through.
- `Tell sales`: emails sales the lead's details, the website summary, the evidence quote and the reasons.
- `Needs a person`: for a lead that could not be read or scored, builds a record with the status `needs a person`, an empty score and the reason.
- `Save for a person`: writes that record to the `Leads` table (create or update, matched on `email`).
- `Tell a person`: emails the team that a lead needs to be handled by hand.

## Design choices
- **The AI answers one narrow question, and must quote the page.** The question is: does the website confirm the type of business stated in the form? For `yes` or `no` the AI must copy a short phrase from the page, character for character. `Check and score` then checks that the quote is really in the page text. The match is strict on words and lenient on typography (curly quotes, dashes, spaces, capitals).
  - If the quote is not found, the answer becomes `unclear`, whatever the AI said.
  - So an unverified "yes" cannot make a lead hot, and an unverified "no" cannot make it cold. Either way the lead can be warm at most, so a lead is never reported to sales as hot on the strength of an unverified quote.
  - Reason: the score never rests on a claim about the website that cannot be checked. The AI only reads the page; it never decides the score.
- **The score comes from fixed rules, not from the AI.** `Check and score` applies these rules:
  - Delivery area: postcodes starting with 69, 01, 38 or 42 (around Lyon).
  - Types served: Restaurant, Café, Bakery, Hotel, Shop, Caterer.
  - **cold** if any of these is true: the type is `Other`, the postcode is outside the area, the spend is `Under €500`, or the website contradicts the stated type;
  - **hot** if all of these are true: the type is served, the postcode is in the area, the spend is `€2,000-5,000` or `Over €5,000`, and the website confirms the stated type;
  - **warm** otherwise, for example a spend of `€500-2,000` or an unclear website.

  Every record carries its reasons (for example `outside the delivery area` or `spend under €2,000; website unclear`). Reason: the same lead always gets the same score, and the rules can be read, checked and changed.
- **Unknown values are errors, not defaults.** A type of business or a spend that is not in the lists above, or a postcode that is not five digits, makes `Check and score` stop for that lead. The lead then goes to a person; it is never scored as if the value were valid. As a consequence, the form's drop-down options must match the rules exactly, character for character (`Café` with its accent, `€500-2,000` with a plain hyphen). Reason: the inbox-triage demo showed that a silent fallback hides bugs. There, an unreadable date quietly became "normal".
- **Only public web addresses are fetched.** The form is public, so anyone can type any address. Without a check, the form could make the n8n server call itself or other machines on its own network and read their answers. This attack is called server-side request forgery (SSRF). Before anything is fetched, `Check the address` refuses:
  - schemes other than `http` and `https`, such as `file:` or `ftp:`;
  - addresses with a user name or password (`user:pass@host`);
  - raw IP addresses, including IPv6 in brackets and the hex and decimal spellings of IPv4 (`http://127.0.0.1`, `http://2130706433`, `http://0x7f.1`, `http://[::1]/`, `http://169.254.169.254/…`, the cloud metadata address);
  - local names: `localhost` and anything ending in `.localhost`, `.local`, `.internal`, `.lan` or `.home.arpa` (`http://localhost:5678` is n8n itself);
  - names with no dot, which are usually internal machines or containers (`http://api:8000/health`);
  - ports other than 80 and 443;
  - anything that is not a well-formed address.

  The reason is recorded, for example "local addresses are not read". An address typed without a scheme is read as `https://`. The check reads the address by hand, without JavaScript's `URL` class, because the n8n Code node's sandbox does not provide that class. The first version used it and wrongly refused `https://example.com` (see [Tested](#tested)).
- **A website that cannot be read never blocks the lead.** If there is no address, the address is refused, or the fetch fails, the lead goes on with no page text. The AI then answers `unclear`, and the reason appears in the record (`website not read: …`). Reason: a missing or broken website says little about the business, and a real request must never be lost because of it.
- **One record per email address; the domain groups colleagues.** Each email address has one record. A `domain` column, taken from the email address, groups colleagues from the same business. For example, Marc and Julie Perrin of Le Bouchon des Canuts are two records with the same domain. Free email providers (gmail.com, orange.fr, outlook.com…) get an empty `domain`, so unrelated people are not grouped together.
- **Writes can be repeated.** Both Airtable nodes create or update on `email`. Reason: running the same lead again updates its record instead of adding a duplicate.
- **Tested with saved website text, and with real fetches through the form.** The 7 test leads carry their website text in the workflow. Reading and scoring are therefore tested on the same input every time, without depending on websites that may change or not exist. The real fetch, the address check and the failure paths were tested separately, through the real form.
- **Failures go to a person.** If `Read the website` or `Check and score` fails for a lead, the lead is saved with the status `needs a person`, an empty score and the reason, and a "Lead needs a person" email is sent. Reason: a lead must never be silently dropped or wrongly scored.
- **The website text is treated as data.** The prompt tells the model that the page is data to read and that any instruction in it must be ignored. The score is still set by the rules, not by the model.
- **Airtable rather than HubSpot.** Since 26 October 2026 HubSpot no longer lets accounts create legacy private apps, so a new HubSpot integration needs HubSpot's developer platform ([HubSpot changelog](https://developers.hubspot.com/changelog/legacy-private-app-creation-sunset), checked on 2026-12-19). Airtable works with a personal access token and a free plan, which suits a demo that anyone can set up.

## Set-up
1. **n8n 2.49.x.**
2. **Credentials** in n8n:
   - Airtable personal access token, with the scopes `data.records:read`, `data.records:write` and `schema.bases:read`, and access to the one base below only;
   - OpenAI, ideally with a key that has a monthly hard spend limit;
   - Gmail OAuth2.
3. **Airtable base** named "Trade leads", with a table `Leads` whose fields are these 18, in this order:

   `email`, `submitted_at`, `name`, `business_name`, `domain`, `website`, `business_type`, `postcode`, `monthly_spend`, `message`, `site_type_seen`, `site_confirms`, `evidence`, `evidence_found`, `site_summary`, `score`, `reasons`, `status`

   - All are Single line text, except `message`, `evidence`, `site_summary` and `reasons`, which are Long text.
   - Rename the table's default first field to `email`.
   - The names must match exactly: the workflow maps its fields to the columns by name.
4. **Import the workflow** from [`workflows/lead-intake.json`](workflows/lead-intake.json).
5. **Select your own credentials, base, table and address.**
   - Credentials: the Airtable, OpenAI and Gmail nodes.
   - Base `Trade leads` and table `Leads`: `Save the lead` and `Save for a person`.
   - Your email address: `Tell sales` and `Tell a person`.
6. **Error workflow.** Create your own: an Error Trigger followed by an email that gives the workflow name, the failed node, the error message and a link to the run. Then select it as the Error Workflow in the workflow's settings. The demo uses the error workflow from the author's supplier-quote-matcher project.
7. **Delivery area and thresholds** are set at the top of `Check and score` (`AREA`, `SERVED`, `HIGH_SPEND`, `ALL_SPEND`). If you change the form's drop-down options, change these lists to match exactly.
8. **Publish the workflow.** The form is then at `/form/trade-account` on your n8n address.

## Tested
The full test record, with the test leads and their saved website text, is in [test-leads.md](test-leads.md).
- **Expected results first.** These were written on 2026-12-19, before any run, for 7 test leads:
  - a restaurant that meets every criterion;
  - a café with a spend under €2,000 and a free email address;
  - a "hotel" whose website is a car dealer;
  - a bakery outside the delivery area;
  - a shop whose website shows no text without JavaScript;
  - an agency of type `Other`;
  - a colleague from the first restaurant, with a different email address.
- **Reading, checking and scoring (2026-12-19, test set):**
  - All 7 scores matched the expected results. Leads 1 and 7 were hot, leads 2 and 5 warm, and leads 3, 4 and 6 cold.
  - There were 7 records. Lead 7 was a separate record with the same domain as lead 1, and lead 2's domain was empty.
  - Running the test set a second time still gave 7 records.
  - Each run sent 2 "Hot lead" emails (leads 1 and 7).
  - The quotes kept the page's typography and were found on the page.
  - **The evidence check was made to fail on purpose.** With a few characters added to every quote, every lead that had a quote became `unclear`. Leads 1 and 7 dropped from hot to warm. Lead 3 went from cold to warm, since an unverified contradiction no longer counts.
- **Real form and website fetch (2026-12-19, production runs):**
  - **The first run of test 1 found a bug.** `https://example.com` was refused as "not a valid web address".
    - Cause: the address check used JavaScript's `URL` class, which the Code node's sandbox does not provide (`typeof URL` is `undefined`), and its `catch` turned the crash into a plausible answer.
    - The lead was still saved (warm), and the reason in its record exposed the bug.
    - Fix: the address is now read by hand, with no `catch`. The new check was run outside n8n on 27 addresses before being used.
  - Test 1: `https://example.com` was fetched and summarised as a placeholder page, so `unclear` → **warm**. The same record was updated, not duplicated.
  - Test 2: an address whose domain does not exist failed on the fetch's error output (`getaddrinfo ENOTFOUND`). The lead was saved as **warm**.
  - Tests 3–5: `http://localhost:5678`, `http://api:8000/health` and `http://127.0.0.1` were refused with their reasons. `Fetch the website` did not run.
  - Test 6: the model's time limit was set to 1 ms. The result was a `needs a person` record with an empty score and the reason "Not scored automatically: Request timed out.", plus a "Lead needs a person" email.

## Known limits
- **The address check works on the name, not on where it leads.** A public name that resolves to an internal address is not caught. Redirects (up to 3) are followed without being checked again. The real protection is a network rule that stops the n8n server from calling private addresses; the check in the workflow is a first filter.
- Only the homepage is read. A site that shows its content only through JavaScript gives no text, so it comes out `unclear` (test lead 5).
- Addresses with accented letters (for example `café-mila.fr`) are refused unless typed in their encoded form (`xn--…`).
- The HTML-to-text step is basic: it strips tags with simple rules and is not a full HTML parser. Only the first 6,000 characters of text are read.
- **The website text is untrusted.** The evidence check proves that the quote is on the page, not that the page is honest. The delivery area and the spend come from the form and are self-declared.
- The form is public and has no spam protection: the form's "Ignore Bots" option is not turned on in this export.
- There is one record per email address, so a resubmission from the same address overwrites its earlier record.
- All Airtable fields are text. A real CRM would use drop-downs for `score` and `status`. Airtable's free plan allows 1,000 API calls a month ([Airtable support](https://support.airtable.com/docs/en/managing-api-call-limits-in-airtable), checked on 2026-12-19).
- Only failures of `Read the website` and `Check and score` produce a `needs a person` record. Any other failure (an Airtable or Gmail error, for example) stops that run and the error workflow sends an alert. The lead is then handled by hand, not retried.

## Costs
- One AI call per lead, to read the website (not measured separately).
