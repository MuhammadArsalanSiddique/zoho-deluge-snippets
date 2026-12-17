# zoho-deluge-snippets

Practical [Zoho Deluge](https://www.zoho.com/deluge/help/) custom-function examples for Zoho CRM, Zoho Books, and Zoho Creator. Each snippet is a starting point you adapt to your own org: replace the placeholder IDs, field API names, and email addresses before using it.

## Snippets

| File | Product | What it does |
| --- | --- | --- |
| [`crm/lead-assignment.deluge`](crm/lead-assignment.deluge) | Zoho CRM | Assigns a new Lead to an owner based on its Lead Source / Industry, and leaves a note on the record. |
| [`books/invoice-reminder.deluge`](books/invoice-reminder.deluge) | Zoho Books | Finds overdue invoices via the Books API and emails each customer a payment reminder. |
| [`creator/webhook-handler.deluge`](creator/webhook-handler.deluge) | Zoho Creator | Receives a webhook payload, validates it, and inserts a record into a Creator form. |

## How to use

1. **CRM** — Setup > Automation > Actions > Custom Functions > Configure Custom Function, paste the code, and trigger it from a workflow rule on Lead creation. Pass the Lead ID as the `leadId` argument.
2. **Books** — Create a connection named `books_connection` (Settings > Developer Space > Connections) with `ZohoBooks.invoices.READ` scope, replace `YOUR_ORGANIZATION_ID`, then run the function on a schedule.
3. **Creator** — Paste the function into a Creator app, publish it as a custom API / webhook endpoint, and point your external system at that URL with a JSON body.

## Notes

- These are examples, not production-hardened code. Test in a sandbox / developer org first.
- Never hard-code real access tokens or passwords in Deluge; use Zoho Connections for authenticated API calls.
- Field API names differ between orgs — check Setup > Modules and Fields (CRM) or your form's field properties (Creator).

## License

MIT — see [LICENSE](LICENSE) if present, otherwise use freely with attribution.
