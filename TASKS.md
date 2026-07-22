# TASKS — digital-literacy-seniors (open digital-literacy & scam-awareness curriculum for older adults)

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-29 · Owner: TBD (maintainer) · Lane: donated

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against
`packages/schema/src/schemas.ts`. Field mapping:

- `id` — stable slug ID, e.g. `dls-arch-001`.
- `title` — the task title from the table.
- `project` — `"digital-literacy-seniors"`.
- `type` — one of `code | research | writing | data | design-spec | maintenance` (the "Type" column).
- `lane` — `"donated"` for all tasks here (no escrow/API spend). A `funded` task would also require
  `fundedBudgetUsd`.
- `priority` — `high | medium | low`.
- `domain` — array, e.g. `["digital-literacy","older-adults","online-safety","accessibility"]`.
- `riskTier` — `low | medium | high` (the "Risk" column). **Scam/fraud, money, and health/gov
  modules are `high`** and gate on credentialed-expert sign-off.
- `urgent` — boolean (default `false`; this is education, not live response).
- `deliverable` — `pr | dataset | document | translation` (the "Deliverable" column).
- `tokenEstimate` — `small | medium | large` (the "Size" column).
- `status` — `open | in-progress | review | delivered | done` (all start `open`).
- `context`, `objective`, `acceptanceCriteria[]`, `output` — task narrative + checkable criteria.
- `resources[]` — source/reference URLs or repo paths.
- `requestor` — partner/requestor (**TO BE SECURED**; `"TBD"` until a partner is named).
- `verifiedNeed` — **`false` until a named partner confirms need in writing** (honest default).
- `outputLicense` — `"MIT"` for code, `"CC-BY-4.0"` for content/translations.

**Reviewer column legend:** `maintainer` (code review), `a11y` (accessibility + senior-usability
reviewer), `content` (adult-education/digital-inclusion domain reviewer), `expert` (credentialed
high-risk reviewer — fraud/consumer-protection, accredited financial counsellor, or licensed
clinician/health-literacy professional, per module), `translation+safety` (competent speaker +
safety-accuracy re-check), `steward` (partner/pilot/outcomes).

**Content review rule (all content tasks):** the author may **not** approve their own work —
`reviewedBy` (author) and `approvedBy` must be distinct people; every approval writes a **PR-tied,
append-only review-log entry** (PR #, commit SHA, `contentVersion`, reviewer + approver, sources
checked, any divergence decision).

**HIGH-risk rule (scam/fraud, money, health/gov tasks):** the module **cannot merge or ship**
without a complete `expertSignoff` (name, credential, scope, date, PR #, commit SHA) from the
relevant credentialed expert — whose `name` must differ from both `reviewedBy` and `approvedBy` —
**plus** "not advice" framing present, jurisdiction-aware reporting links **and `scamPatterns`
entries** verified, the **link-freshness check** green, and the **no-exploitable-behaviour**
checklist passed. The **scam-recognition pre/post quiz is itself high-risk content** and passes the
same expert gate. Enforced by the risk-tier CI gate. These tasks therefore depend on
`dls-expert-014` (expert secured + bounded review rubric + protocol).

**Sequencing rule (M0):** ADR #1 (content format) is decided in **dls-arch-001 before** the content
schema (`dls-data-002`) and any authoring are finalised; until then the schema is provisional and
format-agnostic.

---

## Milestone M0 — Foundation & cold-start

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-arch-001 | ADRs: content format (decide first), UI framework, SW tooling + precache, multi-format pipeline, reporting-links/`scamPatterns`/`terms` model, readability tooling, **abstracted-UI-diagram decision (ADR #7), currency model (ADR #8)** | design-spec | small | low | document | — | maintainer |
| dls-data-002 | Curriculum-unit schema + provenance/review-log + risk-tier/expert-signoff fields + **currency fields (`uiSurfaces`, `vendorStepsUrl`, `reviewByDate`/`staleAfter`), `claudeAssisted`, and `scamPatterns`/`terms` refs** | data | small | low | dataset | dls-arch-001 | maintainer, content |
| dls-site-003 | Accessible offline-capable PWA skeleton (senior-usability defaults, text-size/contrast control, **visible "guidance last checked" stamp**) | code | medium | low | pr | dls-arch-001 | maintainer, a11y |
| dls-ci-004 | CI gates: lint, type, unit, axe a11y, readability, citation lint, **link-freshness check**, risk-tier/expert gate, no-telemetry+affiliate audit, offline smoke E2E | code | medium | low | pr | dls-site-003 | maintainer |
| dls-content-005 | Sample low-risk module "Device Basics", source-cited, plain-language | writing | small | low | document | dls-data-002 | content |

**Acceptance criteria — key tasks**

- **dls-arch-001 (ADRs):**
  - ADR #1 **content format (MDX vs JSON) decided first**; remaining ADRs (UI framework with
    i18n/RTL support as input, SW tooling + precache budget/eviction + content-version manifest,
    multi-format pipeline, reporting-links data model + refresh cadence — shared by `scamPatterns`
    and `terms`, readability metric + Grade-6 target/Grade-8 ceiling, **ADR #7 abstracted/redrawn UI
    diagrams vs. screenshots, and ADR #8 the currency model — `uiSurfaces`/`vendorStepsUrl`
    link-checking, per-unit `reviewByDate`/`staleAfter`, and the "last checked" stamp**) recorded
    with rationale and trade-offs.
  - Each ADR notes its impact on accessibility, offline behaviour, and licence posture.
- **dls-data-002 (curriculum schema):**
  - Captures `id`, localized `title`, `audience[]`, **`riskTier`**, `objectives[]`, `sections`,
    optional `reportingLinks`, **`scamPatterns`/`terms` refs**, **`uiSurfaces[]`**, **`vendorStepsUrl`**,
    **`notAdviceFraming`**, `sources[]` (org/title/url/retrievedDate/sourceLicense), **`claudeAssisted`**,
    `reviewStatus`, `reviewedBy`, `approvedBy` (distinct), optional **`expertSignoff`**
    (name/credential/scope/date/pr/sha), `reviewLogRef`, `lastReviewed`, **`reviewByDate`/`staleAfter`**,
    `lang`, `variant`, `contentLicense`, `contentVersion`.
  - Build-time validation **rejects** a unit missing required citation/review fields, a unit where
    `approvedBy == reviewedBy`, a `riskTier: "high"` unit lacking `expertSignoff` or with
    `notAdviceFraming != true`, **a high unit whose `expertSignoff.name` equals `reviewedBy` or
    `approvedBy`**, and **a unit missing `reviewByDate`**.
  - Format follows ADR #1 (lands first); schema is provisional until then.
- **dls-ci-004 (CI gates):**
  - Fails on lint/type/unit errors, any critical axe violation, readability over the Grade-8
    ceiling for learner text, a missing/invalid citation, **a broken `vendorStepsUrl` or
    `reportingLinks` URL (link-freshness check)**, a high-risk unit without `expertSignoff` (or whose
    `expertSignoff.name` collides with author/approver), **a high-module locale unit missing a human
    safety-reviewer field**, and offline E2E failure. The link-check job is wired to the SW
    forced-refresh path.
  - **No-telemetry/no-PII/no-affiliate** check is defense-in-depth: static audit (trackers,
    analytics, PII fields, outbound commercial/affiliate links) **plus** a runtime
    network-interception E2E that fails on any unexpected outbound request; CSP `connect-src 'none'`
    asserted. A static grep alone does not pass.
- **dls-content-005 (Device Basics sample):**
  - Every claim traceable to a cited source; no verbatim copying; no third-party logos/seals.
  - Plain-language at the Grade-6 target; jargon defined in the glossary; passes content review by
    an approver distinct from the author with a PR-tied review-log entry.

**Definition of Done (M0):** ADRs recorded (content format first; incl. ADR #7 abstracted UI
diagrams + ADR #8 currency model); curriculum schema + provenance/review-log + risk-tier/expert-
signoff + **currency (`uiSurfaces`/`vendorStepsUrl`/`reviewByDate`) + `scamPatterns`/`terms` refs +
`claudeAssisted`** fields defined and CI-validated; installable PWA loads fully offline after first
visit with senior-usability defaults and a **"guidance last checked" stamp**; CI enforces
lint/type/unit/a11y/readability/citation/**link-freshness**/risk-tier/no-telemetry+affiliate/offline
gates; one source-cited, review-passed low-risk module renders from the schema.

---

## Milestone M1 — Core curriculum & accessibility hardening (low/medium)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-content-006 | Modules: "Getting Online" + "Communication (email, video calls, messaging)" | writing | large | medium | document | dls-content-005 | content |
| dls-content-007 | Modules: "Accounts & Passwords" + "Online-Safety Fundamentals" (updates, privacy settings) | writing | large | medium | document | dls-content-005 | content |
| dls-feat-008 | Multi-format pipeline: facilitator guide + slide deck + print + large-print per module | code | large | low | pr | dls-site-003, dls-data-002 | maintainer, a11y |
| dls-a11y-009 | WCAG 2.2 AA hardening + senior-usability checklist + manual assistive-tech audit | code | medium | low | pr | dls-site-003, dls-feat-008 | a11y |
| dls-content-010 | Glossary + shared `terms` data layer (canonical expert-approved safety definitions reused across modules), wired to readability gate + human plain-language check | writing | small | low | document | dls-content-005 | content |

**Acceptance criteria — key tasks**

- **dls-content-006 / dls-content-007 (core modules):**
  - Each module has objectives, plain-language teach section, a worked walkthrough, a **safe
    practice activity** (no real credentials entered), an anonymous self-check, and a "get help"
    section; every claim source-cited; readability at target.
  - "Accounts & Passwords" teaches durable concepts (strong/unique passwords, the *idea* of a
    password manager and 2FA) **product-neutrally** — no named vendor; no instruction to share
    codes/passwords with anyone.
  - Device-/OS-specific steps are minimised in favour of concepts + a link to the vendor's current
    steps (so content doesn't rot on OS updates).
- **dls-feat-008 (multi-format pipeline):**
  - From one source, generates accessible web, print PDF, **large-print** profile, and a facilitator
    slide deck; outputs are content-faithful and pass the a11y/readability gates.
- **dls-a11y-009 (AA + senior usability):**
  - Automated axe/pa11y pass, 0 critical issues across all flows.
  - Documented manual AT audit across the support matrix (NVDA+Firefox/Win, JAWS+Chrome/Win,
    VoiceOver+Safari/macOS·iOS, TalkBack+Chrome/Android, keyboard-only per desktop browser), signed
    off by the qualified accessibility reviewer.
  - **Senior-usability checklist** passes: large default type, contrast, target size/spacing,
    persistent text-size/contrast control, reduced-motion, glossary coverage, print/large-print
    fidelity, **plus (new): the print/large-print outputs are themselves a11y-tested (reflow, paper
    contrast, font embedding); practice activities have no time-limited or precision-dependent
    interaction (no drag-only gestures); and learning-science pedagogy patterns ("you can't break
    it", errorless practice, undo/escape modelling, spaced repetition) are present.**

**Definition of Done (M1):** ≥ 5 low/medium modules content-complete and review-passed; facilitator
guide + slides + print + large-print generated per module; WCAG 2.2 AA (automated + manual) +
senior-usability checklist pass with 0 critical axe issues; readability gate green; glossary live.

---

## Milestone M2 — Safety-critical modules & expert-review gate (HIGH risk)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-expert-014 | Secure credentialed expert reviewer(s) via institutional pipelines (AARP Fraud Watch, state APS, ACFE, AFCPE, health-literacy orgs) + write a **bounded ~2-hour review rubric/checklist** + document the high-risk expert-review protocol | research | medium | high | document | — | maintainer, steward |
| dls-data-011 | Reporting-links **+ `scamPatterns`** data layers (jurisdiction-keyed official channels; tactic → red-flags → FTC/IC3/CISA source → `verifiedDate`) | data | small | high | dataset | dls-data-002, dls-arch-001 | content, expert |
| dls-content-012 | Module: "Scam & Fraud Awareness" (phishing, smishing, tech-support, romance, imposter) | writing | large | high | document | dls-data-011, dls-expert-014 | content, expert |
| dls-content-013 | Module: "Money & Shopping Online Safely" (product-neutral, not financial advice) | writing | medium | high | document | dls-data-011, dls-expert-014 | content, expert |
| dls-content-015 | Module: "Health & Government Services Online" (telehealth/portals, not medical advice) | writing | medium | high | document | dls-data-011, dls-expert-014 | content, expert |

**Acceptance criteria — key tasks**

- **dls-expert-014 (secure experts + rubric + protocol):**
  - Experts are pursued via **institutional pipelines** (AARP Fraud Watch Network, state Adult
    Protective Services, ACFE, AFCPE, health-literacy orgs) rather than relying on an individual,
    since the entire high-risk value is blocked on them (true critical path).
  - At least the **fraud/consumer-protection expert** is secured (named, credential recorded) before
    `dls-content-012` can ship; financial-counsellor and clinical/health-literacy experts secured
    before `dls-content-013`/`dls-content-015` respectively.
  - A **bounded review rubric/checklist** is written so sign-off is a ~2-hour scoped task (verify
    claims vs. sources; "not advice" framing; zero exploitable-behaviour; reporting links +
    `scamPatterns` correct), lowering the volunteer ask.
  - A written review protocol defines the credential bar, what the expert verifies, how
    `expertSignoff` is recorded (with `expertSignoff.name` distinct from author/approver), and the
    re-review cadence.
  - On success, the relevant tasks gain a valid `expertSignoff`; `verifiedNeed` remains `false` until
    a *partner* is secured (a reviewing expert is not a requesting partner).
- **dls-data-011 (reporting-links + scamPatterns data):**
  - Official reporting/help channels stored as `region → {agency, purpose, url, verifiedDate}`;
    links point to **official agencies only** (no commercial "recovery" services); each verified and
    dated; ≥ 1 jurisdiction complete; **link-freshness check green**.
  - **`scamPatterns`** stored as `{tactic, redFlags[], officialSource, jurisdiction?, verifiedDate}`
    sourced to FTC/IC3/CISA, reviewable independently of lesson prose so a new tactic (AI-voice
    grandparent, crypto/investment, toll/text smishing) is added at the pattern level without a
    whole-module re-review; expert confirms each pattern.
- **dls-content-012 (Scam & Fraud Awareness):**
  - Teaches recognition of common elder-targeted scams using **original, clearly-labelled fictional
    fixtures** (no real brand logos/seals, no reproduced real scam messages); scam tactics are drawn
    from the **`scamPatterns`** data layer so the taxonomy stays current without prose rewrites.
  - The **scam-recognition pre/post quiz is high-risk content** and passes the expert gate (a wrong
    answer mis-teaches a fraud-targeted learner).
  - **No exploitable-behaviour instructions** (never "grant remote access / read the code / buy gift
    cards / call the number in the message") — these appear only as red flags; reviewed against the
    guardrail.
  - Carries **"informational, not a substitute for professional advice or law-enforcement guidance"**
    framing; "what to do if it happened" links to jurisdiction-aware official reporting channels via
    `dls-data-011`.
  - **Cannot merge without a complete `expertSignoff`** from the fraud/consumer-protection expert and
    a PR-tied review-log entry; passes readability + a11y gates.
- **dls-content-013 / dls-content-015 (money / health-gov):**
  - Product-neutral and orientation-level; **not financial/medical advice**; "not a substitute for a
    professional" framing present.
  - Expert sign-off from the accredited financial counsellor (money) / licensed clinician or
    health-literacy professional (health-gov) recorded before ship.

**Definition of Done (M2):** Credentialed expert(s) secured via institutional pipeline and a
**bounded review rubric** + protocol documented; reporting-links **and `scamPatterns`** data layers
live and verified for ≥ 1 jurisdiction with **link-freshness green**; all three high modules pass the
risk-tier CI gate (no merge without `expertSignoff`, `expertSignoff.name` distinct from
author/approver), carry "not advice" framing, contain zero exploitable-behaviour instructions, use
only original non-infringing fixtures, and the **scam-recognition quiz is expert-gated**.

---

## Milestone M3 — i18n, plain-language & easy-read variants

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-i18n-016 | i18n framework (catalogs, locale negotiation + safe fallback, bundled offline fonts, RTL-ready) + CI completeness check | code | medium | low | pr | dls-feat-008 | maintainer, a11y |
| dls-l10n-017 | First non-English locale: UI + ≥ 2 core modules (safety-accuracy reviewed) | writing | large | medium | translation | dls-i18n-016, dls-content-007 | translation+safety, content |
| dls-content-018 | Plain-language / easy-read variant of the Scam & Fraud module | writing | medium | high | document | dls-content-012 | content, expert |
| dls-media-019 | Captioned/transcribed video scripts for 2 modules (scripts only; production is backlog) | writing | medium | medium | document | dls-content-006 | content, a11y |

**Acceptance criteria — key tasks**

- **dls-i18n-016 (i18n framework):**
  - Strings externalised; locale negotiation falls back safely to English (never blank/broken safety
    text); bundled offline fonts with required glyph coverage (no runtime web-font fetch); RTL-ready
    layout; build-time completeness check fails CI on missing keys; **high-module locale units
    require a populated human safety-reviewer field (machine translation barred from auto-merge).**
- **dls-l10n-017 (first locale):**
  - UI + ≥ 2 core modules fully localised; translation reviewed for **safety meaning and accuracy**,
    not just fluency; derivative-licence/attribution rules respected; `contentLicense` = CC-BY-4.0.
- **dls-content-018 (easy-read scam variant):**
  - Easy-read variant preserves the **expert-approved safety meaning** of the standard scam module;
    re-checked against that meaning; retains "not advice" framing and reporting links; **re-confirmed
    by the fraud expert** (a simplified variant is a new surface for harm).

**Definition of Done (M3):** i18n framework with CI completeness check; ≥ 1 non-English locale
complete for UI + ≥ 2 core modules with safe fallback; ≥ 1 plain-language/easy-read variant of the
scam module re-confirmed by the expert; video scripts captioned/transcribed; high-module
translations re-verified for safety meaning.

---

## Milestone M4 — Pilot, partner adoption & outcomes

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-partner-020 | Secure a named partner (library/senior-centre/AAA-type body): need, segment, region, language, endorsement | research | medium | medium | document | — | maintainer, steward |
| dls-pilot-021 | Facilitated pilot with anonymous pre/post confidence + scam-recognition instruments | research | medium | medium | document | dls-content-012, dls-a11y-009 | steward, content |
| dls-deploy-022 | Production deployment (HTTPS, versioned cache, safety-correction refresh path) + disclaimer/branding | code | medium | low | pr | dls-a11y-009, dls-i18n-016 | maintainer, steward |
| dls-ops-023 | Outcomes self-report process + content/reporting-link/scam-pattern re-review cadence (currency SLA) + **Claude-assisted currency-triage maintenance job** (diff prose vs. live vendor/FTC pages, flag, draft updates for human+expert review) + auto-flag units past `reviewByDate` | maintenance | small | medium | document | dls-partner-020 | maintainer, steward |

**Acceptance criteria — key tasks**

- **dls-partner-020 (secure partner):**
  - A named library/senior-centre/AAA-type body confirms need in writing (letter of support or MOU)
    and identifies segment, region, and language.
  - On success, `verifiedNeed` flips to `true` and `requestor` is set to the named org across tasks.
- **dls-pilot-021 (pilot + measurement):**
  - A facilitated cohort runs the curriculum; **anonymous, aggregate** pre/post instruments measure
    confidence (5-point self-efficacy) and scam-recognition (quiz); no individual records created.
  - Results reported toward the targets (≥ +1.0 confidence; ≥ +25pp scam-recognition); findings feed
    content fixes.
- **dls-deploy-022 (production deploy):**
  - Static production build over HTTPS; versioned precache via content-version manifest; a
    **non-dismissible safety-correction refresh path** purges and re-fetches any corrected high-risk
    unit so a learner is never stuck on stale fraud/reporting guidance.
  - Visible "not an official agency product unless a named partner endorses it" disclaimer; CC-BY
    attribution + branding terms; no logos/seals.
- **dls-ops-023 (outcomes + freshness):**
  - Privacy-preserving outcomes process (facilitator self-report; no telemetry) using the standard
    template (partner, period, setting, **distinct learners (confirmed)**, flagged estimates,
    region/language, de-dup notes, optional anonymous aggregate pre/post) over a rolling 12-month
    window; counts distinct learners, once per period, de-duplicated across partners at roll-up.
  - Re-review cadence defined as a **committed currency SLA** per surface (reporting links / scam
    patterns / UI steps) with an accountable owner; **reporting links and `scamPatterns` re-verified
    on a shorter cadence** than general content; **units past `reviewByDate` auto-flagged**; a
    **Claude-assisted currency-triage job** diffs unit prose against live vendor "official steps" and
    FTC/IC3 advisories and drafts updates for human + expert review (never auto-merged); content is
    structured so a **non-expert volunteer can refresh a link or scam pattern** without reopening the
    whole module.

**Definition of Done (M4):** Named partner endorsement/adoption on file (`verifiedNeed = true`); a
facilitated pilot run with anonymous pre/post showing confidence + scam-recognition gains; production
build deployed with safe-update strategy and disclaimer; outcomes + re-review cadence operational.
This satisfies the project-level *Definition of Shipped (partner-adopted)*.

**Decision point (so finished work isn't stranded):** if no partner is secured by **6 months after
the M3 production build is ready**, the steward + Hee-Lee Oss governance declare **"Publicly Shipped
(generic public good)"** — criteria (1)–(5) met, deployed and distributed directly/via community
channels, outcomes tracked by best-effort self-report. A later partner endorsement upgrades the
status to "partner-adopted" rather than re-opening launch.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| dls-content-024 | Caregiver-tailored track ("helping a relative get online safely") | writing | medium | medium | document | Family/informal helpers; content + expert review for fraud sections |
| dls-media-025 | Produce captioned video lessons from M3 scripts | design-spec | large | medium | document | Production; transcripts/captions mandatory |
| dls-content-026 | Additional locales + easy-read variants of core modules | writing | large | medium | translation | Partner-driven languages |
| dls-content-027 | "What to do if you've been scammed" deepening, jurisdiction-expanded | writing | medium | high | document | Expert-gated; links only, no case handling |
| dls-feat-028 | On-device practice "scam spotting" activity (safe fixtures, no PII, offline) | code | medium | medium | pr | No real credentials; a11y + content review |
| dls-ops-029 | Periodic re-validation pass vs. updated official guidance + reporting links | maintenance | medium | medium | document | Recurring; high modules re-confirmed by expert |
| dls-sec-030 | Dependency/supply-chain audit + SRI hardening | maintenance | small | low | pr | Recurring |
| dls-feat-031 | Native app-store wrappers (TWA/Capacitor) | code | large | low | pr | Out of launch scope |
| dls-content-032 | Optional, dated, community-maintained "device packs" (iOS/Android tap sequences) | writing | medium | medium | document | Kept OUT of core so core currency isn't hostage to platform steps |
| dls-feat-033 | Extract reusable "how-to-guide engine with currency-tracking" (schema + multi-format build + readability/citation gates + currency + jurisdiction-keyed data layers) | code | large | low | pr | Highest-leverage extraction; reused by sibling content projects |
| dls-feat-034 | "Authoritative-source currency & citation" MCP server (`check_link_freshness`, `fetch_official_steps`, `latest_scam_advisories`, `verify_reporting_channel`) | code | large | medium | pr | Shared infra powering currency-by-design across Hee-Lee Oss how-to projects |
| dls-content-035 | Facilitator-training mini-track ("teach the volunteer how to teach") | writing | medium | low | document | Reuses corpus with a framing layer |

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task. `verifiedNeed` is `false` and `requestor` is
`"TBD"` because **no partner org is secured yet** (honest default per the plan).

```json
{
  "id": "dls-arch-001",
  "title": "ADRs: content format (decide first), UI framework, SW tooling, multi-format pipeline, reporting-links/scamPatterns/terms model, readability tooling, abstracted-UI-diagram decision, currency model",
  "project": "digital-literacy-seniors",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["digital-literacy", "older-adults", "online-safety", "accessibility", "software"],
  "riskTier": "low",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "small",
  "status": "open",
  "context": "digital-literacy-seniors is an open, accessible, facilitator-ready curriculum teaching older adults device/internet basics and, critically, scam/fraud awareness. The scam/fraud, money, and health/government modules are high-risk and gate on credentialed-expert sign-off. This task records the foundational architecture decisions so the content schema and renderers can be built on a settled basis.",
  "objective": "Record the M0 ADRs with rationale and trade-offs, deciding the content format FIRST (the schema and renderers depend on it), then the UI framework (i18n/RTL support as input), service-worker tooling + precache budget/eviction + content-version manifest, the multi-format output pipeline (web/print/large-print/plain-language/slides), the jurisdiction-keyed reporting-links data model (shared by scamPatterns and terms) + refresh cadence, the readability tooling + Grade-6 target / Grade-8 hard ceiling, ADR #7 abstracted/redrawn UI diagrams vs. screenshots, and ADR #8 the currency model (uiSurfaces/vendorStepsUrl link-checking, per-unit reviewByDate/staleAfter, last-checked stamp).",
  "acceptanceCriteria": [
    "ADR #1 (content format: MDX vs JSON) is decided first and explicitly noted as a prerequisite for the curriculum schema and authoring",
    "ADRs recorded for UI framework (with i18n/RTL/accessibility support as a hard input), SW tooling + precache budget/eviction + content-version manifest, multi-format pipeline, reporting-links/scamPatterns/terms data model + refresh cadence, and readability metric + Grade-6 target/Grade-8 ceiling",
    "ADR #7 (abstracted/redrawn UI diagrams over screenshots) and ADR #8 (currency model: uiSurfaces/vendorStepsUrl CI link-checking, reviewByDate/staleAfter, last-checked stamp) recorded",
    "Each ADR states its impact on accessibility, offline behaviour, and licence/provenance posture",
    "Decisions are consistent with the project guardrails (zero telemetry/PII, no affiliate links, paraphrase+cite, high-risk expert gate)"
  ],
  "resources": [
    "C:\\code\\hee-lee-oss\\planning\\projects\\digital-literacy-seniors\\PLAN.md",
    "C:\\code\\hee-lee-oss\\packages\\schema\\src\\schemas.ts",
    "C:\\code\\hee-lee-oss\\docs\\good-deed-definition.md",
    "https://www.w3.org/WAI/WCAG22/quickref/"
  ],
  "output": "A design-spec document recording the M0 architecture decision records (ADRs) with rationale, trade-offs, and guardrail-impact notes, content format decided first.",
  "requestor": "TBD",
  "verifiedNeed": false,
  "outputLicense": "MIT"
}
```

---

## Generated task index

> Auto-generated by Hee-Lee Oss task-decomposition on 2026-06-29. All 31 tasks validated against
> `packages/schema/src/schemas.ts` (taskSchema, draft-07). Fan-out: none (no explicitly
> enumerated dimensions in the backlog). Seeds kept: `dls-arch-001` (unchanged).

| File | ID | Title | Type | Size | Risk | Deliverable | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dls-arch-001.json | dls-arch-001 | ADRs: content format (decide first), UI framework, SW tooling, multi-format pipeline, reporting-links model, readability tooling | design-spec | small | low | document | open |
| dls-data-002.json | dls-data-002 | Curriculum-unit schema + provenance/review-log + risk-tier/expert-signoff fields | data | small | low | dataset | open |
| dls-site-003.json | dls-site-003 | Accessible offline-capable PWA skeleton (senior-usability defaults, text-size/contrast control) | code | medium | low | pr | open |
| dls-ci-004.json | dls-ci-004 | CI gates: lint, type, unit, axe a11y, readability, citation lint, risk-tier/expert gate, no-telemetry+affiliate audit, offline smoke E2E | code | medium | low | pr | open |
| dls-content-005.json | dls-content-005 | Sample low-risk module: Device Basics (source-cited, plain-language) | writing | small | low | document | open |
| dls-content-006.json | dls-content-006 | Modules: Getting Online + Communication (email, video calls, messaging) | writing | large | medium | document | open |
| dls-content-007.json | dls-content-007 | Modules: Accounts & Passwords + Online-Safety Fundamentals (updates, privacy settings) | writing | large | medium | document | open |
| dls-feat-008.json | dls-feat-008 | Multi-format pipeline: facilitator guide + slide deck + print + large-print per module | code | large | low | pr | open |
| dls-a11y-009.json | dls-a11y-009 | WCAG 2.2 AA hardening + senior-usability checklist + manual assistive-tech audit | code | medium | low | pr | open |
| dls-content-010.json | dls-content-010 | Glossary of plain-language terms (jargon to simple definitions), wired to readability gate | writing | small | low | document | open |
| dls-data-011.json | dls-data-011 | Reporting-links data layer (jurisdiction-keyed official scam-reporting/help channels) | data | small | high | dataset | open |
| dls-content-012.json | dls-content-012 | Module: Scam & Fraud Awareness (phishing, smishing, tech-support, romance, imposter scams) | writing | large | high | document | open |
| dls-content-013.json | dls-content-013 | Module: Money & Shopping Online Safely (product-neutral, not financial advice) | writing | medium | high | document | open |
| dls-expert-014.json | dls-expert-014 | Secure credentialed expert reviewer(s) + document the high-risk expert-review protocol | research | medium | high | document | open |
| dls-content-015.json | dls-content-015 | Module: Health & Government Services Online (telehealth/portals, not medical advice) | writing | medium | high | document | open |
| dls-i18n-016.json | dls-i18n-016 | i18n framework (catalogs, locale negotiation + safe fallback, bundled offline fonts, RTL-ready) + CI completeness check | code | medium | low | pr | open |
| dls-l10n-017.json | dls-l10n-017 | First non-English locale: UI + 2 or more core modules (safety-accuracy reviewed) | writing | large | medium | translation | open |
| dls-content-018.json | dls-content-018 | Plain-language / easy-read variant of the Scam & Fraud module | writing | medium | high | document | open |
| dls-media-019.json | dls-media-019 | Captioned/transcribed video scripts for 2 modules (scripts only; production is backlog) | writing | medium | medium | document | open |
| dls-partner-020.json | dls-partner-020 | Secure a named partner (library/senior-centre/AAA-type body): need, segment, region, language, endorsement | research | medium | medium | document | open |
| dls-pilot-021.json | dls-pilot-021 | Facilitated pilot with anonymous pre/post confidence + scam-recognition instruments | research | medium | medium | document | open |
| dls-deploy-022.json | dls-deploy-022 | Production deployment (HTTPS, versioned cache, safety-correction refresh path) + disclaimer/branding | code | medium | low | pr | open |
| dls-ops-023.json | dls-ops-023 | Outcomes self-report process + content and reporting-link re-review cadence | maintenance | small | medium | document | open |
| dls-content-024.json | dls-content-024 | Caregiver-tailored track: helping a relative get online safely | writing | medium | medium | document | open |
| dls-media-025.json | dls-media-025 | Produce captioned video lessons from M3 scripts | design-spec | large | medium | document | open |
| dls-content-026.json | dls-content-026 | Additional locales and easy-read variants of core modules (partner-driven languages) | writing | large | medium | translation | open |
| dls-content-027.json | dls-content-027 | What to do if you have been scammed: deepening with jurisdiction expansion | writing | medium | high | document | open |
| dls-feat-028.json | dls-feat-028 | On-device practice scam-spotting activity (safe fixtures, no PII, offline) | code | medium | medium | pr | open |
| dls-ops-029.json | dls-ops-029 | Periodic re-validation pass vs. updated official guidance and reporting links | maintenance | medium | medium | document | open |
| dls-sec-030.json | dls-sec-030 | Dependency/supply-chain audit and SRI hardening | maintenance | small | low | pr | open |
| dls-feat-031.json | dls-feat-031 | Native app-store wrappers (TWA/Capacitor) | code | large | low | pr | open |

**Counts:** 31 total task files (1 seed + 30 generated). Validation: ALL VALID (31/31).
