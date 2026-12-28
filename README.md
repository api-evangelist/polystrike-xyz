# Polystrike

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Polystrike records the Polymarket post-count markets for Elon Musk and Ted Cruz on X and Donald Trump on Truth Social. For each open market it keeps its own count, the XTracker count that settles the market and the number shown on the Polymarket page, along with the posts, bucket prices and order books behind them. Developers and agents read the record over a REST API, a WebSocket, a remote MCP server and Parquet files, using an API key or a per-call x402 payment in USDC on Base. Files older than 30 days are open under CC BY 4.0.

**Areas:** Company · Finance · Data · Prediction-Market · Cryptocurrency · Social Media · Market Data

## Polystrike on APIs.io

Everything profiled for Polystrike is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/polystrike-xyz/](https://apis.io/providers/polystrike-xyz/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Polystrike History API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-history-api/) — Returns counter snapshots, bucket prices, order books and every captured post for an account, with deleted posts and the counted verdict, paged by cursor.
- [Polystrike Metadata API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-metadata-api/) — Returns the live counters and the gaps between them for each open market window, and recent posts marked as counted or not counted.
- [Polystrike Performance API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-performance-api/) — Returns the error record of past settled Elon Musk events by horizon, with the resolved range and observed count for each event.
- [Polystrike Bucket Prices API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-predictions-api/) — Returns the counters, posting pace and Polymarket price of each bucket for the open windows, under the /prediction path. It carries no forecasts.
- [Polystrike System API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-system-api/) — Checks API health, issues trial keys, claims a Data key from a USDC payment and takes waitlist requests.
- [Polystrike Account API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-account-api/) — The account API from Polystrike, for account.
- [Polystrike Bulk API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-bulk-api/) — The bulk API from Polystrike, for bulk.
- [Polystrike Usage API](https://apis.io/apis/polystrike-xyz/polystrike-xyz-usage-api/) — The usage API from Polystrike, for usage.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Polystrike live counters](https://apis.io/asyncapis/polystrike-xyz/polystrike-xyz-live-counters-asyncapi/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [polystrike-xyz-mcp.yml](https://apis.io/servers/polystrike-xyz/polystrike-xyz-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Polystrike Agentic Access](https://apis.io/agentic-access/polystrike-xyz/polystrike-xyz-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [Approval](https://apis.io/schemas/polystrike-xyz/polystrike-xyz-approval/)
- [KeyClaimRequest](https://apis.io/schemas/polystrike-xyz/polystrike-xyz-key-claim-request/)
- [KeyPaymentIntent](https://apis.io/schemas/polystrike-xyz/polystrike-xyz-key-payment-intent/)
- [KeyTrialRequest](https://apis.io/schemas/polystrike-xyz/polystrike-xyz-key-trial-request/)
- [WaitlistRequest](https://apis.io/schemas/polystrike-xyz/polystrike-xyz-waitlist-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Polystrike Xyz Context](https://apis.io/jsonld/polystrike-xyz/polystrike-xyz-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Polystrike Openapi Overlay](https://apis.io/overlays/polystrike-xyz/polystrike-xyz-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Polystrike API Rules](https://apis.io/rules/polystrike-xyz/polystrike-xyz-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Polystrike Authentication](https://apis.io/security/polystrike-xyz/polystrike-xyz-authentication/)
- [Polystrike Domain Security](https://apis.io/security/polystrike-xyz/polystrike-xyz-domain-security/)
- [Polystrike Vulnerability Disclosure](https://apis.io/security/polystrike-xyz/polystrike-xyz-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Polystrike Scopes](https://apis.io/scopes/polystrike-xyz/polystrike-xyz-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Polystrike Plans Pricing](https://apis.io/plans/polystrike-xyz/polystrike-xyz-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Polystrike Rate Limits](https://apis.io/rate-limits/polystrike-xyz/polystrike-xyz-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://polystrike.xyz/)
- [Documentation](https://polystrike.xyz/docs/)
- [Getting started](https://polystrike.xyz/docs/guides/quickstart/)
- [API reference](https://polystrike.xyz/docs/api/overview/)
- [Pricing](https://polystrike.xyz/#pricing)
- [Sign up](https://polystrike.xyz/#get-key)
- [Blog](https://polystrike.xyz/research)
- [Terms of service](https://polystrike.xyz/terms)
- [Privacy policy](https://polystrike.xyz/privacy)
- [Status](https://polystrike.xyz/status)

## API Evangelist rating

**Kin Score 38.5** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.7 |
| Contract quality | 57.9 |
| Contract governance | 22.0 |
| Operational transparency | 33.3 |
| Developer ergonomics | 46.9 |
| Access clarity | 4.3 |

**Agent readiness 30.5** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 20.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/polystrike-xyz/](https://apis.io/providers/polystrike-xyz/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Polystrike: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/polystrike-xyz/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
