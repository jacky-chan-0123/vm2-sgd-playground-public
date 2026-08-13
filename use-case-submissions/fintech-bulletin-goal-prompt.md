# Goal Prompt: Fintech Bulletin

## Objective

Design and implement a recurring **Fintech Bulletin** using a multi-agent workflow similar in assurance and editorial discipline to the existing regulatory bulletin, but focused on fintech and bank product innovation.

The bulletin should identify, assess and explain meaningful innovations in banking products, customer propositions, payments, trade finance and financial infrastructure. It should help a human reader understand what changed, why it matters, how the innovation works, who may benefit, what enables or constrains adoption, and what comparable banks or fintech teams should investigate next.

Hong Kong is the primary market. Singapore and the United Kingdom are secondary comparison markets. Include global developments only when they are unusually material, precedent-setting or clearly transferable to Hong Kong.

Illustrative topics include stablecoins and tokenised money; digital assets; embedded finance; open banking and APIs; AI-enabled banking products; digital identity and onboarding; payments; programmable settlement; tokenisation; trade and supply-chain finance; SME banking; regtech; wealthtech; insurtech where it intersects with banking; and new uses of public or shared digital infrastructure. One example is [PAObank's use of PCS to replace traditional freight documentation](https://hongkongbusiness.hk/news/paobank-uses-pcs-replace-traditional-freight-documentation).

This is an innovation-intelligence bulletin, not investment advice, product approval, legal advice, regulatory advice or an endorsement of featured firms.

## Intended users and value

The intended users are banking, fintech, product, strategy, innovation, digital, technology and risk professionals who currently monitor fragmented public announcements, regulator material, company releases, infrastructure developments and financial news manually.

The workflow should reduce discovery and synthesis effort while preserving source traceability and human judgment. Its value is not merely summarising news: it should compare propositions, identify genuine novelty, distinguish launch from pilot or aspiration, and translate developments into practical product and operating-model implications.

## Public-information boundary

Use public information only. Never require or ingest internal bank information, customer information, credentials, confidential documents, non-public commercial plans or content behind an authenticated account.

Prefer canonical and primary evidence:

- company, bank and fintech product announcements;
- HKMA, SFC, BIS Innovation Hub, Cyberport, HKSTP and relevant Hong Kong infrastructure or industry bodies;
- MAS and Singapore public-sector or industry sources;
- FCA, Bank of England, UK Finance and relevant UK public sources;
- BIS, FSB, IMF, World Bank and recognised international standard setters;
- public technical documentation, APIs, product pages, white papers and case studies;
- reputable financial and technology news for discovery and corroboration.

Use secondary reporting to discover or contextualise an item, but retain a primary source where available. Never invent product availability, adoption, customer outcomes, transaction volumes, legal status or commercial impact.

## Coverage priorities

Apply the following jurisdiction order:

1. **Hong Kong — primary:** include material local launches, pilots, partnerships, infrastructure, product changes and operating-model innovations.
2. **Singapore — comparator:** include developments with a credible Hong Kong product, infrastructure or regulatory-market lesson.
3. **United Kingdom — comparator:** include developments with a credible Hong Kong lesson, especially in open banking, payments, digital assets, digital identity and product governance.
4. **Global — selective:** include only developments that are exceptional in scale, establish a new pattern, affect shared infrastructure or have a specific transferable mechanism for Hong Kong.

Do not turn the bulletin into a generic fintech-news feed. Suppress funding announcements, awards, conference promotion, vague partnerships, rebranded existing products and unsupported claims unless they reveal a material product or infrastructure change.

## Agent and runtime architecture

Use independent Hermes profiles with separate instructions, configuration, credentials, sessions, memory and runtime state. Sharing a project workspace or structured run artifacts must not collapse profile isolation.

Only one profile has a long-running messaging gateway:

### Orchestrator — persistent gateway

The orchestrator is the sole human-facing Telegram gateway and remains running. It accepts run, status, recovery and configuration requests; starts the deterministic workflow; reports durable state; and presents final review/delivery status. It must not perform every specialist role itself or bypass stage contracts.

All other profiles are invoked on demand by the deterministic runner for a bounded assignment, then exit. They do not run messaging gateways and do not post directly to Telegram.

### Scout/extractor — on demand

Collects eligible items from assigned sources and publication windows. Captures canonical URL, issuer, jurisdiction, publication date, product/innovation category, launch status and source evidence. Deduplicates before creating an item. It does not decide final significance.

### Assessor — on demand

Triages novelty, credibility, materiality and Hong Kong relevance. Distinguishes live launch, limited pilot, proof of concept, announced plan, research and marketing claim. Rejects duplicates and low-substance promotion. It identifies the affected customer, product, channel, infrastructure and credible transferable mechanism.

### Analyst — on demand

Explains how the innovation works and compares it with the prior approach. Assesses customer problem, proposition, participants, process, technology or infrastructure, business model, adoption evidence, dependencies, interoperability, economics where evidenced, operating-model implications, risk/control considerations and Hong Kong transferability. Separates source facts, interpretation, recommendation and open questions.

### Writer — on demand

Produces a concise, executive-readable bulletin from validated analyses only. Leads with what is genuinely new and why it matters. Uses neutral language, preserves uncertainty, avoids hype and includes visible canonical sources.

### Auditor — on demand

Acts as the independent fail-closed quality gate. Checks factual support, source quality, novelty, launch status, jurisdiction, comparison, unsupported commercial claims, legal/regulatory overstatement, duplication, formatting and source links. It cannot edit or deliver the bulletin; it returns pass/fail and bounded rework instructions.

Keep the exact number and names of on-demand profiles proportionate to the first working version. Combining roles requires a documented reason and must preserve independent final review.

## Deterministic workflow

Implement a deterministic runner that owns sequencing and durable state:

1. Define the publication window and assigned sources.
2. Discover and fetch evidence with verified TLS.
3. Deduplicate against a seen ledger and event/product families.
4. Assess eligibility, novelty, materiality and jurisdiction relevance.
5. Analyse validated high-value items.
6. Write one run-specific draft.
7. Audit every rendered item against evidence and format contracts.
8. Permit one bounded rework cycle.
9. Require human review before any publication or external use.
10. Record terminal status and idempotent delivery state if delivery is later enabled.

The runner—not the orchestrator or specialists—owns run IDs, assignments, retries, timeouts, checkpoints, resume, holds, artifact paths, hashes, metrics and delivery eligibility. Recovery resumes the original run and must not silently start a fresh extraction or select a stale draft.

## Assessment method

For each candidate, assess:

- **Evidence:** Is there a canonical source and corroboration for material claims?
- **Status:** Is it launched, in production, a pilot, proof of concept, planned, proposed or merely discussed?
- **Novelty:** What is materially different from the prior product or process?
- **Problem and user:** Which customer or operational problem is addressed, and for whom?
- **Mechanism:** What product, process, data, technology, network, partnership or infrastructure makes it work?
- **Adoption:** Is there evidenced usage, reach, transaction activity or customer outcome? If not, say so.
- **Hong Kong relevance:** Is the connection direct or a specific transferable comparison?
- **Commercial significance:** What revenue, cost, access, speed, risk, distribution or customer-experience implication is credibly supported?
- **Execution dependencies:** Which partners, standards, licences, data, APIs, networks, vendors or customer behaviours are required?
- **Risk and control:** What material conduct, fraud, AML/CFT, cyber, privacy, resilience, model, third-party, legal or product-governance considerations arise?
- **Confidence and unknowns:** Which conclusions are facts, assessments or open questions?

A prominent firm or fashionable technology does not by itself make an item material.

## Bulletin output

Use this order:

1. **Executive summary** — no more than five decision-useful bullets.
2. **Hong Kong innovation** — primary section.
3. **Singapore and UK comparators** — label them as comparisons, not Hong Kong requirements or guaranteed local opportunities.
4. **Global signals** — only exceptional and transferable items.
5. **Watch list** — credible early developments not yet mature enough for a full item.
6. **Coverage** — sources attempted, status, item count and concise reason.

Each full item should state:

- innovation and organisation;
- jurisdiction and status;
- customer/problem addressed;
- what changed and how it works;
- evidence of adoption or the absence of it;
- why it matters for Hong Kong;
- practical considerations or questions;
- canonical source and primary source where different.

Do not present a pilot as a live product, a press-release claim as a measured outcome, overseas permission as Hong Kong permission, or analyst inference as fact.

## Quality, safety and operational controls

- Use verified HTTPS only; never bypass TLS verification.
- Respect source access controls and terms; do not evade paywalls or authentication.
- Preserve downloaded evidence and provenance per run.
- Use stable item IDs, atomic writes and schema validation.
- Deduplicate repeated reporting and publish a later update only for a material new fact.
- Fail closed when evidence is insufficient for a material claim.
- Keep credentials, Telegram authorization, recipient data and runtime state outside Git.
- Do not identify the bulletin as speaking for any employer or financial institution.
- Require human review before publication or decision use.
- Clearly state that outputs are public-information learning artifacts and not advice.

## First working version

Build a narrow, testable version before expanding:

- Hong Kong-first coverage with a small curated source register;
- Singapore and UK comparison buffers;
- a tightly capped global buffer;
- one persistent orchestrator gateway;
- bounded on-demand specialist profile calls;
- deterministic run state, resume and one rework cycle;
- Markdown draft output with canonical links;
- synthetic tests and manual review; and
- no automatic external delivery until evidence, audit and idempotency controls are proven.

Initial topic taxonomy may include stablecoins/tokenised money, payments, trade finance, SME banking, open banking/APIs, digital identity/onboarding and AI-enabled products. Add categories only when recurring evidence justifies them.

## How to know it is wrong

Treat these as testable failure cases:

- a duplicate or promotional item is presented as meaningful innovation;
- a pilot or intention is described as a production launch;
- a secondary headline is used when a contradictory primary source exists;
- an adoption, savings, revenue or customer-benefit claim lacks evidence;
- foreign regulatory or market conditions are represented as applying in Hong Kong;
- a technical mechanism is invented or materially oversimplified;
- material dependencies, risks or unknowns are omitted;
- the draft contains an item not traceable to current-run evidence;
- an on-demand agent acts outside its assignment or posts directly to messaging; or
- a failed run is described as complete.

Test these cases using synthetic fixtures and known public examples. The auditor and human reviewer should be able to identify and reject them.

## Learning goals

The use case should teach the team how to:

- operate one persistent gateway with multiple isolated on-demand profiles;
- separate deterministic orchestration from specialist model judgment;
- distinguish genuine product innovation from marketing noise;
- compare jurisdictions without false equivalence;
- preserve source-backed claims across a multi-agent pipeline;
- design deduplication, checkpoints, bounded rework and fail-closed audit; and
- produce concise innovation intelligence that remains useful without internal data.

## Completion criteria

Do not call the use case complete until:

- the orchestrator is the only long-running gateway;
- every specialist has an independent Hermes profile and bounded role;
- the deterministic runner can execute and resume a full no-send run;
- source, item, analysis, draft and audit contracts validate;
- Hong Kong priority and comparator/global caps are enforced;
- novelty and launch-status errors are covered by tests;
- every published claim is traceable to current-run public evidence;
- audit fails closed and rework is bounded;
- no credentials or private information enter Git or artifacts; and
- a human-reviewed sample bulletin demonstrates useful, non-hyped fintech and bank product innovation intelligence.
