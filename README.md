# n8n automation demos

Working n8n workflows for small businesses. Each one was built in the n8n editor, tested against a
written set of test cases with expected results, and exported as-is. Each demo has its own folder
with the workflow exports, the test cases and their results, and a README that explains what the
workflow does, why it is built that way, how to set it up and what its limits are.

## Demos
- [Inbox triage](inbox-triage/): reads customer emails, logs them in a Google Sheet with their
  urgency, and drafts a reply to each quote request for a person to approve.
- [Lead intake](lead-intake/): takes trade-account requests from a web form, checks each one
  against the business's own website, scores it hot, warm or cold with fixed rules, saves it in
  Airtable and tells sales about hot leads.
