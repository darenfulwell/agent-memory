# Memory Index

## global/

- [User profile](global/user-profile.md) — Daren Fulwell, Field CTO at IP Fabric, interests and working style
- [Community references](global/reference-communities.md) — NAF Slack, AutoCon, Packet Pushers, Network to Code
- [Quiz short answers before writing](global/feedback-quiz-short-answers.md) — don't elaborate/infer detail into memory or wiki from a compressed answer; ask first
- [Socratic challenge calibration](global/feedback-socratic-challenge-calibration.md) — when grilling an idea, target 2-4 questions at the current refined claim, don't treat an illustrative example as load-bearing
- [Career history](global/user-career-history.md) — full career timeline 1992–present, starting right after his BSc (Manchester Met, Mason Communications, Royal & Sun Alliance, HBOS, BT, VocaLink, Barclays, BT iNet, ANS Group, MAG, IP Fabric roles, #init6), education, and 8 technical certifications (CCIE #20443, CCDE 20150041, AWS/Azure/DevNet), sourced from LinkedIn 2026-11-27

## projects/

### llm-wiki

- [Wiki workflow feedback](projects/llm-wiki/feedback-wiki-workflow.md) — ingest patterns, link style, scope limits for operating the wiki efficiently
- [People page feedback](projects/llm-wiki/feedback-people-pages.md) — always enrich people pages with LinkedIn via Brave; `/details/experience/` is the key URL
- [External artifact language](projects/llm-wiki/feedback-external-artifact-language.md) — zone/boundary vocab stays in the wiki; translate to standard networking terms for Confluence, whiteboards, SA-facing materials
- [Wiki writing style feedback](projects/llm-wiki/feedback-wiki-writing-style.md) — land the practical implication after a structural claim, don't leave it for the reader to derive
- [Conceptual page development feedback](projects/llm-wiki/feedback-conceptual-page-development.md) — let Daren iteratively restate/refine a concept across turns before drafting a full page rewrite
- [External confidentiality feedback](projects/llm-wiki/feedback-external-confidentiality.md) — strip customer names/tickets/internal roadmap before anything leaves the wiki for an external audience
- [Wiki write-access feedback](projects/llm-wiki/feedback-wiki-write-access.md) — in Claude Code sessions, write directly to wiki/ per CLAUDE.md; the llm-wiki-rules skill's read-only guidance doesn't apply here
- [Wiki-context workflow feedback](projects/llm-wiki/feedback-wiki-context-workflow.md) — run `/wiki-context <topic>` at the start of coding/planning sessions to seed wiki terminology and frameworks
- [Wiki-context skill workflow](projects/llm-wiki/feedback-wiki-context-workflow.md) — run /wiki-context <topic> before coding/requirements sessions; skill+command both needed; outputs context block + requirements questions
- [Wiki content ownership](projects/llm-wiki/feedback-wiki-content-ownership.md) — wiki = Daren's personal strategic thinking, not official IP Fabric positions; frame accordingly when citing; only treat as confirmed when explicitly stated
- [Genesis capture](projects/llm-wiki/feedback-genesis-capture.md) — always add a brief genesis callout in Notes when a page was prompted by a conversation or question that isn't self-evident from the source; captures the why behind the page, not just the what
- [Podcast-watch transcript fetching](projects/llm-wiki/project-podcast-watch-transcripts.md) — iTunes Lookup API + spoken.md episode ID trick; why full transcripts can't be automated unattended; browser-download workflow for on-demand pulls
- [Artifact workflow feedback](projects/llm-wiki/feedback-artifact-workflow.md) — Claude Code has no shareable artifact links; use claude.ai web (Chat/Cowork) for those; bridge via MD transcript or Claude Doc

### ipfabric-product

- [Project context](projects/ipfabric-product/project-ipfabric.md) — what IP Fabric is, key domain concepts incl. AIM, competitive landscape (NetBrain/Forward AI-backend findings), ongoing themes
- [IPF Cloud model timeline](projects/ipfabric-product/project-ipf-cloud-model.md) — Cloud zone experiment deferred to IPF 8.1 (end Aug 2026); AWS site AWS:890561831523/eu-central-1
- [Predicted snapshot pipeline](projects/ipfabric-product/project-predicted-snapshot.md) — Vinny's snapshot modifier tool closes the propagation model loop; predicted snapshot feeds IP Fabric native analysis for impact diffing
- [IP Fabric product repo](projects/ipfabric-product/reference-ipfabric-product-repo.md) — D:\users\daren\repos\ipfabric-product; key paths for device JSON schema (writers/) and Postgres types (models/)
- [Continuous discovery initiative](projects/ipfabric-product/project-continuous-discovery.md) — why/architecture, NetBrain/Forward/AIM competitive positioning, live Confluence draft (PM space, page 6519455794, still unpublished)
- [Partner enrichment reasoning feedback](projects/ipfabric-product/feedback-partner-enrichment-reasoning.md) — check for a live dependency vs. one-time transfer before calling a partner enrichment "coopetition risk"
- [Interface state architecture feedback](projects/ipfabric-product/feedback-interface-state-architecture.md) — interface operational state (l1/l2) is the protocol-agnostic ground truth for mutation modelling; protocol tables (STP, OSPF adjacencies) are consequences, not the primary signal
- [Personal vs. product projects feedback](projects/ipfabric-product/feedback-personal-vs-product-projects.md) — Prediction Engine, Segmentation Analysis, and Continuous Discovery are Daren's personal R&D, not shipped IP Fabric product or roadmap; AIM is the exception (real/shipping)

### field-cto-strategy

- [Content strategy status](projects/field-cto-strategy/project-content-strategy-status.md) — Gartner Agentic NetOps MQ config-push exclusion risk, Kathleen's open reservations (Tech Field Day mix, AutoCon), Computacenter Chief Technologist vacancy; full strategy at llm-wiki `field-cto-content-strategy.md`

### agent-harness

- [Agent harness design](projects/agent-harness/project-agent-harness-design.md) — design history for this repo and the planned shared-memory repo, including the build log

All files above (`global/` and `projects/`) are canonical here — the Claude Code memory path for the llm-wiki project holds only pointer stubs.
