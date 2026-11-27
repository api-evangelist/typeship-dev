# Typeship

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

Typeship is the Agent Experience company that builds client‑side interfaces for APIs. By pointing Typeship at an OpenAPI or GraphQL spec it can generate a CLI, an MCP server, or native SDKs for TypeScript, Python, and Go. It keeps these interfaces up‑to‑date as the contract evolves, automatically testing changes, opening pull requests with changelogs, and ensuring compatibility. Typeship also offers an API, CLI, and MCP server for automating the generation process, with public documentation and markdown twins for all pages.

**Areas:** Agent Experience · API Generation · SDK · CLI · MCP

## Typeship on APIs.io

Everything profiled for Typeship is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/typeship-dev/](https://apis.io/providers/typeship-dev/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Typeship API Keys API](https://apis.io/apis/typeship-dev/typeship-dev-api-keys-api/) — List and revoke keys. Creation is console-only.
- [Typeship Deliveries API](https://apis.io/apis/typeship-dev/typeship-dev-deliveries-api/) — Where each Target's package goes, such as a GitHub repository or a hosted MCP endpoint.
- [Typeship Drafts API](https://apis.io/apis/typeship-dev/typeship-dev-drafts-api/) — One reviewed package change per Target, its files, conflict decisions, and history recovery.
- [Typeship Files API](https://apis.io/apis/typeship-dev/typeship-dev-files-api/) — Immutable file snapshots from Spec Revisions, Generations, and Drafts, read in bounded chunks.
- [Typeship Generations API](https://apis.io/apis/typeship-dev/typeship-dev-generations-api/) — One attempt to produce one Target from one immutable Spec Revision.
- [Typeship Organization API](https://apis.io/apis/typeship-dev/typeship-dev-organization-api/) — The organization behind the presented credential and its defaults.
- [Typeship Packages API](https://apis.io/apis/typeship-dev/typeship-dev-packages-api/) — Generate one package from an inline or URL Spec without creating a Project, and download it.
- [Typeship Projects API](https://apis.io/apis/typeship-dev/typeship-dev-projects-api/) — One API product, its Spec, shared generated-client defaults, and generation controls.
- [Typeship Releases API](https://apis.io/apis/typeship-dev/typeship-dev-releases-api/) — Immutable package versions a Target released, and their registry publishing.
- [Typeship Spec Revisions API](https://apis.io/apis/typeship-dev/typeship-dev-spec-revisions-api/) — Immutable resolved graphs and the exact source files Projects observed and generated from.
- [Typeship Specs API](https://apis.io/apis/typeship-dev/typeship-dev-specs-api/) — Authored API source, patches, GraphQL settings, Diagnostic policy, and current revision.
- [Typeship Targets API](https://apis.io/apis/typeship-dev/typeship-dev-targets-api/) — Independently configured CLI, MCP, and SDK products.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Typeship Dev Webhooks](https://apis.io/asyncapis/typeship-dev/typeship-dev-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Typeship Agentic Access](https://apis.io/agentic-access/typeship-dev/typeship-dev-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [CreateProjectRequest](https://apis.io/schemas/typeship-dev/typeship-dev-create-project-request/)
- [DeliveryResponse](https://apis.io/schemas/typeship-dev/typeship-dev-delivery-response/)
- [GenerationResult](https://apis.io/schemas/typeship-dev/typeship-dev-generation-result/)
- [Spec](https://apis.io/schemas/typeship-dev/typeship-dev-spec/)
- [SpecUpdateRequest](https://apis.io/schemas/typeship-dev/typeship-dev-spec-update-request/)
- [TargetCreateRequest](https://apis.io/schemas/typeship-dev/typeship-dev-target-create-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Typeship Dev Context](https://apis.io/jsonld/typeship-dev/typeship-dev-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Typeship API Rules](https://apis.io/rules/typeship-dev/typeship-dev-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Typeship Authentication](https://apis.io/security/typeship-dev/typeship-dev-authentication/)
- [Typeship Domain Security](https://apis.io/security/typeship-dev/typeship-dev-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Typeship Plans Pricing](https://apis.io/plans/typeship-dev/typeship-dev-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Typeship Rate Limits](https://apis.io/rate-limits/typeship-dev/typeship-dev-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://typeship.dev/)
- [Documentation](https://typeship.dev/docs)
- [Getting started](https://typeship.dev/docs/quickstart)
- [API reference](https://typeship.dev/docs/api/releases/getRelease)
- [Pricing](https://typeship.dev/pricing)
- [Terms of service](https://typeship.dev/legal/terms)
- [Privacy policy](https://typeship.dev/legal/privacy)

## API Evangelist rating

**Kin Score 65.1** — strong · rubric 0.27.0 · scored 2026-11-27

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 69.8 |
| Contract governance | 79.1 |
| Operational transparency | 36.3 |
| Developer ergonomics | 54.0 |
| Access clarity | 73.2 |

**Agent readiness 70.9** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | unknown |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/typeship-dev/](https://apis.io/providers/typeship-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Typeship: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/typeship-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
