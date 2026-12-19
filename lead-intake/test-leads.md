# Lead intake: test leads and expected results

The business is the same fictional food wholesaler as in the inbox-triage demo. Restaurants, cafés,
bakeries, hotels, shops and caterers ask to open a trade account through a form; the workflow reads
the website they give, scores the lead with fixed rules, saves it in Airtable and tells sales about
hot leads.

All names, email addresses and domains below are fictional (`.example` is a domain reserved for
examples). The workflow never sends anything to a lead.

The test set replays these 7 requests through `Run test leads` → `Test leads`, with the website text
saved in advance (`page_text`), so the reading and the scoring are tested on the same input every
time. The real website fetch is tested separately (see the end of this file).

## Scoring rules (written before any run)

- **Delivery area:** postcodes starting with 69, 01, 38 or 42 (around Lyon).
- **Types served:** Restaurant, Café, Bakery, Hotel, Shop, Caterer.
- **cold** if the type is `Other`, or the postcode is outside the area, or spend is `Under €500`,
  or the website contradicts the stated type.
- **hot** if the type is served, the postcode is in the area, spend is `€2,000-5,000` or
  `Over €5,000`, and the website confirms the stated type.
- **warm** otherwise.
- The AI must back "the website confirms" with a short quote from the page. If the quote is not
  found in the page text, the answer becomes `unclear`.
- Free email addresses (gmail.com, orange.fr…) get an empty `domain`, so unrelated people are not
  grouped together.

## Expected results (written on 2026-12-19, before any run)

| # | Business | Stated type | Postcode | Spend | Website says | Score | Main reason |
|---|---|---|---|---|---|---|---|
| 1 | Le Bouchon des Canuts | Restaurant | 69004 | €2,000-5,000 | confirms | **hot** | all criteria met |
| 2 | Café Mila | Café | 69100 | €500-2,000 | confirms | **warm** | spend under €2,000 |
| 3 | Hôtel des Alpes | Hotel | 38000 | Over €5,000 | **contradicts** (a car dealer) | **cold** | website contradicts the form |
| 4 | Boulangerie du Vieux-Port | Bakery | 13002 | €2,000-5,000 | confirms | **cold** | outside the delivery area |
| 5 | Épicerie Fine Bellecour | Shop | 69002 | €2,000-5,000 | **unclear** (JavaScript-only page) | **warm** | website unclear |
| 6 | Pixel & Co | Other | 69003 | Over €5,000 | (any answer) | **cold** | type not served |
| 7 | Le Bouchon des Canuts (Julie Perrin) | Restaurant | 69004 | €2,000-5,000 | confirms | **hot** | all criteria met |

Also expected:
- 7 records in Airtable; lead 7 is a **separate record** from lead 1, with the **same domain**
  (`bouchon-des-canuts.example`).
- Lead 2's `domain` is empty (free address).
- Running the test set a second time still gives 7 records.
- 2 "hot lead" emails (leads 1 and 7).

## The test leads

| # | Name | Email | Website | Message |
|---|---|---|---|---|
| 1 | Marc Perrin | marc@bouchon-des-canuts.example | https://www.bouchon-des-canuts.example | Nous cherchons un fournisseur pour la crèmerie et l'épicerie sèche. |
| 2 | Mila Haddad | cafe.mila.demo@gmail.com | https://cafe-mila.example | Livraison le matin si possible. |
| 3 | Nadia Rey | contact@hotel-des-alpes.example | https://hotel-des-alpes.example | Hôtel de 40 chambres, petit-déjeuner et restaurant. |
| 4 | Paul Ferrand | bonjour@boulangerie-vieuxport.example | https://boulangerie-vieuxport.example | Livrez-vous à Marseille ? |
| 5 | Sofia Conti | hello@epicerie-bellecour.example | https://epicerie-bellecour.example | Produits fins et épicerie italienne. |
| 6 | Hugo Martin | contact@pixel-and-co.example | https://pixel-and-co.example | Nous organisons des événements pour nos clients. |
| 7 | Julie Perrin | julie@bouchon-des-canuts.example | https://www.bouchon-des-canuts.example | Je complète la demande de Marc pour notre deuxième salle. |

Saved website text (`page_text`):

1 and 7. *Le Bouchon des Canuts – Restaurant lyonnais à la Croix-Rousse. Cuisine traditionnelle :
quenelles de brochet, tablier de sapeur, cervelle de canut. Menu du midi à 19 €. Ouvert du mardi au
samedi, midi et soir. Réservations par téléphone.*

2. *Café Mila – coffee shop de quartier à Villeurbanne. Cafés de spécialité torréfiés à Lyon,
pâtisseries maison et brunch le week-end. Ouvert tous les jours de 8 h à 18 h.*

3. *Garage des Alpes – concession automobile à Grenoble. Véhicules neufs et d'occasion, atelier de
mécanique et de carrosserie. Essais sur rendez-vous.*

4. *Boulangerie du Vieux-Port – boulangerie artisanale au cœur de Marseille. Pains au levain,
viennoiseries pur beurre et pâtisseries. Ouvert 7 jours sur 7 dès 6 h 30.*

5. *You need to enable JavaScript to run this app.*

6. *Pixel & Co – agence de communication digitale à Lyon. Création de sites web, gestion des réseaux
sociaux et identité visuelle pour les commerçants.*

## Real website fetch (tested separately, through the real form)

Each test is a form submission with Restaurant / 69001 / €2,000-5,000, the name "Form test N" and
the email `testN@demo-lead.example`.

| Test | Input website | Expected |
|---|---|---|
| 1 | `https://example.com` (a real public website) | fetched; text read; a summary in the record |
| 2 | `https://no-such-site-4821.example` (a domain that does not exist) | fetch fails; `site_confirms` = `unclear`; the lead is still saved |
| 3 | `http://localhost:5678` | refused before any fetch |
| 4 | `http://api:8000/health` | refused before any fetch (no dot in the name: an internal container) |
| 5 | `http://127.0.0.1` | refused before any fetch (raw IP address) |
| 6 | `https://example.com`, with the reading model's time limit set to 1 ms | `needs a person` record and email; no score |

## Results

### Reading, checking and scoring (2026-12-19, test set)

| # | Business | Seen on the site | Website confirms | Quote found on the page | Score | Reasons |
|---|---|---|---|---|---|---|
| 1 | Le Bouchon des Canuts | Restaurant | yes | yes | **hot** | type served; in the delivery area; spend €2,000 or more; website confirms |
| 2 | Café Mila | Café | yes | yes | **warm** | spend under €2,000 |
| 3 | Hôtel des Alpes | Other | **no** ("Garage des Alpes – concession…") | yes | **cold** | website contradicts the form |
| 4 | Boulangerie du Vieux-Port | Bakery | yes | yes | **cold** | outside the delivery area |
| 5 | Épicerie Fine Bellecour | Unclear | unclear | (no quote) | **warm** | website unclear |
| 6 | Pixel & Co | Other | yes (stated "Other") | yes | **cold** | type not served |
| 7 | Le Bouchon des Canuts (Julie Perrin) | Restaurant | yes | yes | **hot** | type served; in the delivery area; spend €2,000 or more; website confirms |

- All 7 scores match the expected table.
- 7 records; lead 7 is a separate record with the same domain as lead 1; lead 2's domain is empty.
- Running the test set a second time still gives 7 records.
- 2 "Hot lead" emails per run (leads 1 and 7).
- The quotes keep the page's typography (for example the dash in "Le Bouchon des Canuts – Restaurant
  lyonnais…") and were found on the page.
- **The evidence check was shown to fail on purpose:** with a few characters added to every quote,
  every lead that had a quote became `unclear`; leads 1 and 7 dropped from hot to warm, and lead 3
  went from cold to warm, since an unverified contradiction no longer counts.

### Real form and website fetch (2026-12-19, production runs)

- **First run of test 1: a bug found.** `https://example.com` was refused as "not a valid web
  address". Cause: the address check used JavaScript's `URL` class, which the n8n Code node's
  sandbox does not provide (confirmed with a one-line probe: `typeof URL` is `undefined`), and its
  `catch` turned the crash into a plausible answer. The lead was still saved (warm), and the reason
  in the record exposed the bug. Fix: the address is now read by hand, with no `catch`; the new
  check was run outside n8n on 27 addresses (including `http://2130706433`, `http://0x7f.1`,
  `http://[::1]/` and `http://169.254.169.254/…`) before being used.

| Test | Result |
|---|---|
| 1 | Fetched (`Fetch the website` → success); summary: "The website text is a placeholder example domain and does not describe a business."; `unclear` → **warm**. The same record was updated, not duplicated |
| 2 | Fetch failed on its error output: "could not be fetched (getaddrinfo ENOTFOUND no-such-site-4821.example)"; **warm**; lead saved |
| 3 | Refused: "local addresses are not read"; `Fetch the website` did not run |
| 4 | Refused: "internal names are not read"; `Fetch the website` did not run |
| 5 | Refused: "raw IP addresses are not read"; `Fetch the website` did not run |
| 6 | `needs a person`, reasons "Not scored automatically: Request timed out.", empty score; "Lead needs a person" email |
