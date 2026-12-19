# n8n automation demos

One folder per demo (for example `inbox-triage/`). Each holds its n8n exports in `workflows/`, its
test emails and results, and a README written for clients.

## Rules
- Never hand-edit n8n exports. Change the workflow in the n8n editor and export it again.
- Before anything is committed, check every export:
  - it contains `"pinData": {}`;
  - it contains no secrets: `grep -rn -e 'sk[-]' -e 'GOCSPX[-]' . --exclude-dir=.git` finds nothing
    (the brackets stop this line from matching itself).
- Never read or create `.env`.
- Do not commit or push unless asked.
