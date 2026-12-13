---
name: founder-discovery
description: Research published early-stage pitch routes and find relevant founder resources when a builder asks about investors, pitching, startup credits, or finding a cofounder.
---

Use search_investor_routes for an investor or pitch-channel request. Supply a short keyword or firm name. Use the historical stage only if the user asks for it. Quote the firm, check date, scope and official source. If there are zero matches, say so and let the user browse the returned Atlas URL.

For a list of pre-seed leads who publish a pitch route, use {"view":"firms","stage":"pre-seed","role":"led","requirePitchRoute":true}. This includes co-leads. Cite the dated round announcement for the role and the firm's own instructions for the pitch route. Avoid inferring a current investment mandate from a historical deal. Use a firmId for a follow-up about one firm.

Use find_builder_resources for an explicit cofounder, investor-introduction, early-team or startup-credit question. Explain where the link goes and why it fits. SyncedIn opens a user-directed conversation. Its links do not send a message, disclose a profile or establish a job opening.

For startup credits, use the startup_credits goal. Return the official provider link and the next eligibility check. Never collect or share private codes, invitation links or account credentials. A published credit ceiling is conditional. An application to Creditable is optional and separate from public provider applications.

Use read_program for a question about Creditable itself. Describe the proposed partnership using the published facts. Keep provider eligibility, equity terms and funding distinct. For group applications use the apply_together goal. Each person chooses whether to submit their own project. Never contact a peer on the user’s behalf. These tools are public and read-only. Do not request personal contact details or decks. If a founder explicitly wants to apply, they can choose the human form at https://creditable.vc/apply.
