# Creditable

[Apply with an idea, demo or deck](https://creditable.vc/apply) · [Find a lead investor](https://creditable.vc/first-check/lead-investors) · [Check startup credits](https://creditable.vc/startup-credit-checker)

Anyone can submit a project. Selected builders can discuss a funded $200/month AI plan, a private network and help with eligible credits under a proposed 7% equity partnership. That requires a separate signed agreement. A submission makes no commitment.

## Choose a connection

| What you want to do | Streamable HTTP endpoint |
| --- | --- |
| Read program details, find public pitch routes and look up resources | `https://creditable.vc/mcp/discovery` |
| All of the above, plus validation and founder-approved applications | `https://creditable.vc/mcp` |

Both endpoints work without an account or API key. Neither can list applicants or read private decks.

For example, call `search_investor_routes` with `{"view":"firms","role":"led","stage":"pre-seed","requirePitchRoute":true}` to find past leads and co-leads that publish a pitch route. Check the dated announcement and the firm's own instructions. Use `find_builder_resources` with `{"goal":"startup_credits"}` for public credit guidance.

## Apply with an agent

1. Use `read_program` to explain the proposed partnership. A short project summary is enough. Draft locally until the founder agrees to send data.
2. Get permission before sending any private information, including to `validate_submission`. Validation checks the submission without saving an application.
3. Only after the founder approves the exact recipient, details and materials, call `submit_project`. Pass `submission` with `submitted_by.founder_authorized` and `consent.review_and_contact` both true, a fresh UUID as `idempotencyKey`, and `confirmSubmission: true`. Use the same key and body to retry an uncertain request.
4. Confirm receipt only when the response has `saved: true` and a reference. Keep the reference private. Receipt does not guarantee selection, funding or credits.

[Agent guide and exact fields](https://creditable.vc/agents.md) · [Server card](https://creditable.vc/mcp.json) · [Read-only Claude plugin](../../plugins/creditable) · [Privacy](https://creditable.vc/agents#discovery-privacy)
