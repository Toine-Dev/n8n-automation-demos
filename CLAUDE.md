# n8n automation demos

One folder per demo (for example `inbox-triage/`). Each holds its n8n exports in `workflows/`, its
test emails and results, and a README written for clients.

## Rules
- Never hand-edit n8n exports. Change the workflow in the n8n editor and export it again.
- Before anything is committed, check every export:
  - it contains `"pinData": {}`;
  - it contains no secrets: `grep -rn -e 'sk[-]' -e 'GOCSPX[-]' -e '[p]at[A-Za-z0-9]\{14\}[.]' . --exclude-dir=.git --exclude=.env`
    finds nothing (the brackets stop this line from matching itself; the third pattern is an
    Airtable personal access token: "pat", 14 characters, then a dot).
- Never read or create `.env`.
- Do not commit or push unless asked.
