# DataCrunch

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

DataCrunch is a European (Finland-based) GPU cloud offering on-demand and reserved NVIDIA GPU instances (H200, H100, B200, A100, L40S, V100) plus a serverless inference and container deployment platform. Its REST API at https://api.datacrunch.io/v1 uses OAuth2 client-credentials to issue Bearer tokens and exposes instances, instance types, availability, images, SSH keys, startup scripts, volumes, balance, and serverless containers, with an OpenAI-compatible inference endpoint for deployed models.

**Areas:** GPU Cloud · Infrastructure · Compute · Inference · Serverless · Europe

## DataCrunch on APIs.io

Everything profiled for DataCrunch is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/datacrunch/](https://apis.io/providers/datacrunch/)** — or go straight to one of the APIs or properties below.

### APIs (22)

- [DataCrunch Balance API](https://apis.io/apis/datacrunch/datacrunch-balance-api/) — The Balance API from DataCrunch — 1 operation(s) for balance.
- [DataCrunch Images API](https://apis.io/apis/datacrunch/datacrunch-images-api/) — The Images API from DataCrunch — 2 operation(s) for images.
- [DataCrunch Instance Availability API](https://apis.io/apis/datacrunch/datacrunch-instance-availability-api/) — The Instance Availability API from DataCrunch — 2 operation(s) for instance availability.
- [DataCrunch Instance Types API](https://apis.io/apis/datacrunch/datacrunch-instance-types-api/) — The Instance Types API from DataCrunch — 1 operation(s) for instance types.
- [DataCrunch Instances API](https://apis.io/apis/datacrunch/datacrunch-instances-api/) — The Instances API from DataCrunch — 2 operation(s) for instances.
- [DataCrunch Locations API](https://apis.io/apis/datacrunch/datacrunch-locations-api/) — The Locations API from DataCrunch — 1 operation(s) for locations.
- [DataCrunch Serverless Containers API](https://apis.io/apis/datacrunch/datacrunch-serverless-containers-api/) — The Serverless Containers API from DataCrunch — 8 operation(s) for serverless containers.
- [DataCrunch SSH Keys API](https://apis.io/apis/datacrunch/datacrunch-ssh-keys-api/) — The SSH Keys API from DataCrunch — 2 operation(s) for ssh keys.
- [DataCrunch Startup Scripts API](https://apis.io/apis/datacrunch/datacrunch-startup-scripts-api/) — The Startup Scripts API from DataCrunch — 2 operation(s) for startup scripts.
- [DataCrunch Volumes API](https://apis.io/apis/datacrunch/datacrunch-volumes-api/) — The Volumes API from DataCrunch — 4 operation(s) for volumes.
- [DataCrunch Authentication API](https://apis.io/apis/datacrunch/datacrunch-authentication-api/) — The Authentication API from DataCrunch — 1 operation(s) for authentication.
- [DataCrunch Clusters API](https://apis.io/apis/datacrunch/datacrunch-clusters-api/) — Deploy and manage clusters. **Beta:** Clusters API is under active development and may change without notice.
- [DataCrunch Container Registry API](https://apis.io/apis/datacrunch/datacrunch-container-registry-api/) — The Container Registry API from DataCrunch — 1 operation(s) for container registry.
- [DataCrunch Container Types API](https://apis.io/apis/datacrunch/datacrunch-container-types-api/) — The Container Types API from DataCrunch — 1 operation(s) for container types.
- [DataCrunch Instance groups API](https://apis.io/apis/datacrunch/datacrunch-instance-groups-api/) — The Instance groups API from DataCrunch — 2 operation(s) for instance groups.
- [DataCrunch Journal API](https://apis.io/apis/datacrunch/datacrunch-journal-api/) — Operations related to activity journal and audit log for cloud resources. **Beta:** Journal and audit log API is under active development and may change…
- [DataCrunch Long Term API](https://apis.io/apis/datacrunch/datacrunch-long-term-api/) — The Long Term API from DataCrunch — 3 operation(s) for long term.
- [DataCrunch Managed Endpoints API](https://apis.io/apis/datacrunch/datacrunch-managed-endpoints-api/) — The Managed Endpoints API from DataCrunch — 1 operation(s) for managed endpoints.
- [DataCrunch Object Storage API](https://apis.io/apis/datacrunch/datacrunch-object-storage-api/) — S3-compatible object storage. Manage access keys, and buckets. Read more about our object storage support…
- [DataCrunch Private Networks (internal) API](https://apis.io/apis/datacrunch/datacrunch-private-networks-internal-api/) — The Private Networks (internal) API from DataCrunch — 4 operation(s) for private networks (internal).
- [DataCrunch Serverless Jobs API](https://apis.io/apis/datacrunch/datacrunch-serverless-jobs-api/) — The Serverless Jobs API from DataCrunch — 9 operation(s) for serverless jobs.
- [DataCrunch Volume Types API](https://apis.io/apis/datacrunch/datacrunch-volume-types-api/) — The Volume Types API from DataCrunch — 1 operation(s) for volume types.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [DataCrunch Agentic Access](https://apis.io/agentic-access/datacrunch/datacrunch-agentic-access/)

#### JSON Schema (61)

The data models the API reads and writes.

- [AccessKeyPublicResponseDto](https://apis.io/schemas/datacrunch/datacrunch-access-key-public-response-dto/)
- [AddKeyDto](https://apis.io/schemas/datacrunch/datacrunch-add-key-dto/)
- [AddScriptDto](https://apis.io/schemas/datacrunch/datacrunch-add-script-dto/)
- [BalanceResponseDto](https://apis.io/schemas/datacrunch/datacrunch-balance-response-dto/)
- [BucketNameAvailabilityResponseDto](https://apis.io/schemas/datacrunch/datacrunch-bucket-name-availability-response-dto/)
- [BucketNameRequestDto](https://apis.io/schemas/datacrunch/datacrunch-bucket-name-request-dto/)
- [ClusterAvailabilityResponseDto](https://apis.io/schemas/datacrunch/datacrunch-cluster-availability-response-dto/)
- [ClusterType](https://apis.io/schemas/datacrunch/datacrunch-cluster-type/)
- [ContainerDeploymentTemplateDetailPublicApiDto](https://apis.io/schemas/datacrunch/datacrunch-container-deployment-template-detail-public-api-dto/)
- [ContainerDeploymentTemplatePublicApiDto](https://apis.io/schemas/datacrunch/datacrunch-container-deployment-template-public-api-dto/)
- [ContainerRegistryPricingResponseDto](https://apis.io/schemas/datacrunch/datacrunch-container-registry-pricing-response-dto/)
- [ContainerType](https://apis.io/schemas/datacrunch/datacrunch-container-type/)
- [CreateAccessKeyPublicDto](https://apis.io/schemas/datacrunch/datacrunch-create-access-key-public-dto/)
- [CreateAccessKeyPublicResponseDto](https://apis.io/schemas/datacrunch/datacrunch-create-access-key-public-response-dto/)
- [CreateDeploymentPublicApiDto](https://apis.io/schemas/datacrunch/datacrunch-create-deployment-public-api-dto/)
- [CreateInstanceGroupDto](https://apis.io/schemas/datacrunch/datacrunch-create-instance-group-dto/)
- [CreateRegistryCredentialsPublicApiDto](https://apis.io/schemas/datacrunch/datacrunch-create-registry-credentials-public-api-dto/)
- [CreateScaledJobDto](https://apis.io/schemas/datacrunch/datacrunch-create-scaled-job-dto/)
- [CreateVolumePublicDto](https://apis.io/schemas/datacrunch/datacrunch-create-volume-public-dto/)
- [DeleteKeysPublicDto](https://apis.io/schemas/datacrunch/datacrunch-delete-keys-public-dto/)
- [DeleteScriptsDto](https://apis.io/schemas/datacrunch/datacrunch-delete-scripts-dto/)
- [DeployClusterPublicDto](https://apis.io/schemas/datacrunch/datacrunch-deploy-cluster-public-dto/)
- [DeployContainerDeploymentTemplatePublicApiDto](https://apis.io/schemas/datacrunch/datacrunch-deploy-container-deployment-template-public-api-dto/)
- [DeployInstancePublicDto](https://apis.io/schemas/datacrunch/datacrunch-deploy-instance-public-dto/)
- [DeploymentLogEntryPublicApiResponseDto](https://apis.io/schemas/datacrunch/datacrunch-deployment-log-entry-public-api-response-dto/)
- …and 36 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Datacrunch Context](https://apis.io/jsonld/datacrunch/datacrunch-context/)

#### Collections (12)

Postman and Open Collection request collections.

- [DataCrunch Public API](https://apis.io/collections/datacrunch/open-datacrunch/)
- [DataCrunch Public Balance API](https://apis.io/collections/datacrunch/open-datacrunch-balance-api/)
- [DataCrunch Public Balance Images API](https://apis.io/collections/datacrunch/open-datacrunch-images-api/)
- [DataCrunch Public Balance Instance Availability API](https://apis.io/collections/datacrunch/open-datacrunch-instance-availability-api/)
- [DataCrunch Public Balance Instance Types API](https://apis.io/collections/datacrunch/open-datacrunch-instance-types-api/)
- [DataCrunch Public Balance Instances API](https://apis.io/collections/datacrunch/open-datacrunch-instances-api/)
- [DataCrunch Public Balance Locations API](https://apis.io/collections/datacrunch/open-datacrunch-locations-api/)
- [DataCrunch Public Balance OAuth API](https://apis.io/collections/datacrunch/open-datacrunch-oauth-api/)
- [DataCrunch Public Balance Serverless Containers API](https://apis.io/collections/datacrunch/open-datacrunch-serverless-containers-api/)
- [DataCrunch Public Balance SSH Keys API](https://apis.io/collections/datacrunch/open-datacrunch-ssh-keys-api/)
- [DataCrunch Public Balance Startup Scripts API](https://apis.io/collections/datacrunch/open-datacrunch-startup-scripts-api/)
- [DataCrunch Public Balance Volumes API](https://apis.io/collections/datacrunch/open-datacrunch-volumes-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [DataCrunch API Rules](https://apis.io/rules/datacrunch/datacrunch-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [DataCrunch Authentication](https://apis.io/security/datacrunch/datacrunch-authentication/)
- [DataCrunch Domain Security](https://apis.io/security/datacrunch/datacrunch-domain-security/)
- [DataCrunch Vulnerability Disclosure](https://apis.io/security/datacrunch/datacrunch-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [DataCrunch Plans Pricing](https://apis.io/plans/datacrunch/datacrunch-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [DataCrunch Rate Limits](https://apis.io/rate-limits/datacrunch/datacrunch-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [DataCrunch Finops](https://apis.io/finops/datacrunch/datacrunch-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://datacrunch.io)
- [Documentation](https://docs.datacrunch.io/)
- [Getting started](https://docs.verda.com/start-here/user-guides/quickstart/index)
- [API reference](https://api.verda.com/v1/docs)
- [Pricing](https://verda.com/pricing)
- [Changelog](https://docs.verda.com/welcome-to-verda/release-notes/)
- [Blog](https://verda.com/blog)
- [Security](https://vdp.datacrunch.io)
- [Trust centre](https://trust.verda.com)
- [Terms of service](https://verda.com/terms-and-conditions)
- [Privacy policy](https://verda.com/privacy-policy)
- [GitHub](https://github.com/DataCrunch-io)

## API Evangelist rating

**Kin Score 34.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 61.9 |
| Contract governance | 13.6 |
| Operational transparency | 21.4 |
| Developer ergonomics | 32.1 |
| Access clarity | 6.4 |

**Agent readiness 27.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 16.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/datacrunch/](https://apis.io/providers/datacrunch/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for DataCrunch: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/datacrunch/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
