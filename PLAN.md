# PLAN — digital-literacy-seniors (open digital-literacy & scam-awareness curriculum for older adults)

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-29 · Owner: TBD (maintainer) · Lane: donated

## Executive summary

**digital-literacy-seniors** is an open, accessible, facilitator-ready **curriculum** that teaches
older adults the practical basics of using devices and the internet — and, critically, how to
recognise and respond to **scams and online fraud**. It is not an app first and a curriculum
second; it is a **body of openly-licensed learning content** (lessons, plain-language handouts,
large-print and printable versions, facilitator guides, slide decks, practice activities, and a
glossary), delivered through an accessible, offline-capable static site as one of several output
formats. The tone is **calm, respectful, and confidence-building** — adult learners with a
lifetime of competence, not "old people who can't use phones." It never lectures, never
fear-mongers, and never sells anything.

The project is built around one hard reality: **older adults lose more money to fraud than any
other age group, and a single mis-stated instruction can do real harm.** That makes this a
project where *how careful we are* is the whole point. Accordingly the work splits into two
coupled tracks: (1) **curriculum & content engineering** — a structured, versioned content
schema with mandatory source citations, a readability/plain-language gate, and WCAG 2.2 AA plus
**senior-specific usability** baked into CI; and (2) **safety-critical content** — the scam/fraud,
money, and health/government modules, each routed through a **mandatory credentialed-expert
review gate** before it can ship, and each framed as *informational, not a substitute for
professional advice, care, or law-enforcement guidance.*

**Risk posture (read this first).** Hee-Lee Oss classifies the project as **medium risk-tier** overall,
and we honour that for the general device/internet modules. **But three module families —
scam/fraud awareness, money & shopping online, and health/government services online — are
treated as `high` risk** and **cannot ship without credentialed-expert sign-off** (a
fraud-prevention / consumer-protection or elder-protection professional, an accredited financial
counsellor for money content, and a licensed clinician or health-literacy professional for health
content), plus explicit "not advice" framing and **jurisdiction-aware links to official reporting
channels** rather than improvised reporting instructions. This per-module risk split is the
single most important design decision in the plan.

**Honesty note on the partner.** The portfolio entry asserts a community need, but **no named
partner organisation, senior centre, public library, or Area Agency on Aging / Age-UK-type body
has been secured, and no MOU exists.** Until one is, the partner, requestor, and verified-need
status are **TO BE SECURED**, every Task ships with `verifiedNeed = false` and `requestor = "TBD"`,
and the project advances as a generic public good while partner outreach runs in parallel. See
*Problem & beneficiaries* and *Open questions*.

> **Positioning:** the open, expert-reviewed, genuinely accessible curriculum a library or senior
> centre can pick up *for free* and teach tomorrow — calm and respectful, fluent in scams, and
> built so a learner is never steered into the very behaviours fraudsters exploit.

## Problem & beneficiaries

**The problem.** Millions of older adults are excluded from, or made unsafe by, everyday digital
life. Existing material is fragmented across agency PDFs and vendor "tips" pages; much of it is
inaccessible (small type, jargon, English-only, poor screen-reader support), out of date, or
quietly commercial (it exists to sell antivirus, a VPN, or a phone). Scam/fraud guidance in
particular is scattered, region-specific, and easy to get dangerously wrong — and older adults
are the population fraudsters target most aggressively (phishing, phone/text "smishing",
tech-support scams, romance scams, grandparent/imposter scams, fake-invoice and gift-card scams).
A free, calm, accurate, **expert-reviewed, accessibility-first** curriculum that a trusted local
institution can simply teach does not meaningfully exist in the open.

**Who is helped (beneficiaries).**
- **Older adults** with low-to-moderate digital confidence — the primary learners — including
  those with **low vision, hearing loss, reduced dexterity/tremor, and mild cognitive change**,
  and those for whom English is a second language.
- **Frontline facilitators** who teach them: public-library staff, senior-centre and community-
  centre coordinators, Area Agencies on Aging / councils on aging, U3A / Age-UK-type volunteers,
  faith and mutual-aid groups, and "digital navigator" / digital-inclusion programmes.
- **Family caregivers** who informally help an older relative get online safely and want
  trustworthy, non-patronising material to share.

**Verified need / partner org: TO BE SECURED.** The general need (digital exclusion and
elder-targeted fraud) is **well-documented by public agencies** and we treat it as real for
foundation work. The *specific* need — which learner segment, region, language, and scam types to
prioritise — must be confirmed in writing by **at least one named partner** (library system,
senior centre, or Area-Agency-on-Aging-type body) before the project-level *Definition of
Shipped* is met. Until then the need is **plausible but unverified**; M0–M2 proceed; partner
endorsement gates the final "shipped (partner-adopted)" state.

## Competitive landscape & differentiation

The space is crowded with *good, free* resources — but they are overwhelmingly (a) **copyrighted /
not openly relicensable**, (b) **vendor- or single-org grant-funded** (with attendant currency and
neutrality questions), and/or (c) **portal/program-shaped** rather than a forkable, expert-gated,
openly-licensed corpus. That combination is the opening.

**Who else is in this space.**
- **AARP Senior Planet / OATS** — the category leader for older adults specifically (1.5M+ users/yr,
  live classes, AARP Fraud Watch behind it). But the content is **AARP-copyrighted**, US-centric, and
  delivered as live classes — it does **not** hand a library a self-contained, offline, printable,
  forkable kit.
- **Be Connected (Australian eSafety Commissioner + Good Things Foundation)** — the closest model to
  our ambition (630+ resources, 2M+ learners, govt-funded to 2028, online-safety-first). But it is
  **Australia-specific and Crown-copyright** — reporting channels, Scamwatch and MyGov are
  jurisdiction-bound and **not portable/relicensable** to the US/UK without a rebuild. That lock-in is
  precisely the gap a jurisdiction-keyed open curriculum fills.
- **GCFGlobal / GCF LearnFree (Goodwill)** — enormous breadth (2,300+ lessons), library mindshare,
  but **all-rights-reserved / not openly licensed** (cannot be forked, localised, or re-hosted offline
  without permission), general-audience, not senior- or scam-specialised.
- **DigitalLearn.org (Public Library Association / ALA)** — library-native, plain-language, bilingual,
  ~6th-grade — exactly our facilitator audience. But it is basic-skills-focused (light on deep
  scam/money/health-gov), and its **free-to-use status is not clearly free-to-relicense** (free to use
  ≠ CC-BY to fork/modify) — to be confirmed (Open question).
- **Age UK / Learn My Way (UK), Google (Grow with Google + AARP), Apple guides** — trusted but
  **UK-specific or vendor-interested** (steer learners into one ecosystem), copyrighted, and the
  instruction-guide format re-documents changing UIs — the exact **UI-rot** trap this plan avoids.
- **Cyber-Seniors, EveryoneOn** — a *delivery* program and an *access/affordability* nonprofit
  respectively; **complementary, not competitive** (they get people online; we teach them to be safe).
  This suggests distribution **partnerships over competition** (Open question).

**Why we win (differentiators — the moat).**
1. **Truly open, forkable, jurisdiction-portable.** CC-BY content + MIT code + region-keyed
   reporting/scam data = the only "take it, translate it, rebrand it, host it offline, teach it
   tomorrow" option. AARP/GCF/Age UK/Be Connected **cannot** be forked; we can. A library or
   senior-centre in any country can translate and host our corpus as its own.
2. **Expert-gated, source-cited, "not advice" safety modules** with a PR-tied review log (named
   credential/scope/date) — transparency competitors do not publish.
3. **Accessibility + senior-usability as enforced CI gates** (axe/pa11y + manual AT matrix +
   senior-usability checklist + readability gate), with a **published** matrix — verifiable, not
   asserted.
4. **Currency-by-design** (durable concepts, abstracted UI diagrams, dated vendor links, CI
   link-checking, visible "last checked" stamps) vs. competitors' silent UI rot.
5. **Zero-PII, product-neutral, no-ads** — a defensible duty of care toward a fraud-targeted
   population; no vendor steers learners into an ecosystem.
6. **Single-source multi-format** (web + offline PWA + print + large-print + easy-read + slides) —
   meets learners and facilitators where they are, including on paper and on poor-wifi.

**Grounding the need (cited, current).** FTC: older-adult reported fraud losses hit **$2.4B in 2024
(~4× the 2020 figure)**, with true losses estimated far higher due to underreporting, and impersonation
scams stealing $100k+ rose four-fold. FBI IC3: **$4.885B across 147,127 elder-fraud complaints in 2024
(+43% YoY)**. This validates the "elders lose more than any group" premise *and* argues for the
`scamPatterns` currency layer below — a frozen 2026 taxonomy understates a threat that grows yearly.

## Goals and non-goals

**Goals.**
- Ship a **complete, openly-licensed curriculum** (CC-BY-4.0) covering device basics → getting
  online → communication → accounts & passwords → online-safety fundamentals → **scam/fraud
  awareness** → money/shopping online → health/government services online → getting further help.
- Make every safety-critical module (**scam/fraud, money, health/gov**) pass a **mandatory
  credentialed-expert review gate** before it ships, with "informational, not advice" framing.
- Be **genuinely accessible** to older adults: WCAG 2.2 AA as a hard gate **plus** senior-specific
  usability (large default type, high contrast, ~Grade-6 plain language, generous targets/spacing,
  minimal jargon, a glossary, and large-print + printable output formats).
- Be **facilitator-ready**: every module ships with a facilitator guide, timing, learning
  objectives, a practice activity, and a slide deck a volunteer can teach without prep.
- Be **free, private, and product-neutral**: no ads, no telemetry, no learner accounts, **no PII
  collected**, and **no endorsement of any commercial product or vendor**.
- Support **internationalisation** with at least one non-English locale and **plain-language /
  easy-read** variants.
- Be **truly forkable and jurisdiction-portable**: CC-BY content + region-keyed reporting/scam data
  a library or senior-centre in any country can translate, rebrand, host offline, and teach as its
  own — the open-license gap no incumbent fills.
- Be **current-by-design, not by-calendar**: design content so UI references and scam tactics are
  *change-detected* (per-unit `uiSurfaces`, CI link-checking, abstracted UI diagrams, a separately
  reviewable `scamPatterns` data layer, and a visible "guidance last checked" stamp) — not merely
  flagged once a year.
- Be **measurably effective**: improve learner confidence and **scam-recognition** via pre/post
  assessment in a facilitated pilot.

**Non-goals (constraints as identity — these refusals are the brand).**
- **Not live tech support.** We teach; we are not a help desk and never remotely operate a
  learner's device.
- **Not a product recommender.** We never name a "best" antivirus, VPN, phone, or bank, and carry
  **no affiliate links**. Product-neutral or it does not ship.
- **Not advice.** Not legal, financial, medical, or security advice; the money and health modules
  are literacy/orientation only, expert-reviewed, and clearly framed as **not a substitute for a
  professional**.
- **Not a fraud-response service.** We do not handle individual fraud cases, recover money, or
  take reports — we **link to official reporting channels** for the learner's jurisdiction.
- **Never teaches exploitable behaviour.** The curriculum must never instruct a learner to do the
  things scammers ask (grant remote access, read out one-time codes, buy gift cards for a
  caller, "verify" by calling a number in a message). Demonstrations use clearly-marked safe
  fixtures; **learners are never asked to enter real passwords, codes, or card details** in any
  activity.
- **No fear-mongering, no shaming, no ageist framing.** Calm, respectful, dignity-first.
- **No data collection on a vulnerable population.** No accounts, analytics, or trackers, ever.

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. Baselines are zero at project start unless noted. Because
we collect **no learner PII or telemetry**, learning outcomes are measured **only inside a
consented, facilitated pilot** using anonymous pre/post instruments, and reach is **facilitator
self-report** — an honest privacy/measurement trade-off.

| Outcome | Baseline | Target (first 12 months post-launch) | How measured (privacy-preserving) |
| --- | --- | --- | --- |
| Curriculum modules shipped & review-passed | 0 | ≥ 8 modules, each source-cited and reviewed (3 expert-gated) | Review log in repo |
| Safety-critical modules with credentialed-expert sign-off | 0 | 100% of scam/fraud, money, health/gov modules signed off **before** ship | Expert review log (PR-tied) |
| Learner **confidence** gain (self-rated) | n/a | ≥ +1.0 on a 5-point self-efficacy scale, pre→post, in pilot cohorts | Anonymous pre/post survey (pilot only) |
| Learner **scam-recognition** gain | n/a | ≥ +25 percentage-point improvement on an anonymous scam-spotting quiz, pre→post | Anonymous pre/post quiz (pilot only) |
| Accessibility conformance | none | WCAG 2.2 AA verified (0 critical axe issues) **+** senior-usability checklist passed + manual AT audit | Automated (axe/pa11y) + manual screen-reader audit + checklist |
| Readability | none | Core learner text at ~Grade 6 (≤ Grade 8 hard ceiling); jargon defined in glossary | Automated readability gate in CI |
| Facilitator adoption | 0 | ≥ 1 named partner adopts; goal 3 institutions teaching it | Signed letters of support / MOUs (manual record) |
| Languages fully localised (UI + ≥ core modules) | 1 (en) | ≥ 2 languages incl. ≥ 1 plain-language/easy-read variant | Translation completeness check in CI |
| Learners reached (facilitator-reported, opt-in) | 0 | ≥ 1,000 distinct learners over first 12 months post-launch (**aspirational; depends on a secured partner — best-effort under the "generic public good" path**) | Facilitator self-report via standard template (no in-app tracking) |
| Privacy posture | n/a | 0 telemetry endpoints, 0 third-party trackers, 0 PII fields, 0 affiliate links | Static audit + manifest review + **runtime network-interception E2E** (CSP `connect-src 'none'`) |

We deliberately avoid vanity metrics (downloads, stars, page views). **Confidence and
scam-recognition gains are the headline outcomes** — they are what "this helped a real person"
actually means here.

**Reach measurement — windows, denominators, anti-double-counting.** "Learners reached" counts
**distinct learners** (not sessions, downloads, or handouts) over a **rolling 12-month window**
from launch. A facilitator counts a learner **once per reporting period** even across multiple
classes; learners served by more than one partner are de-duplicated by the steward at roll-up
(best-effort, attested, overlap noted) rather than summed; recurring classes count the learner,
not each session; estimates are recorded **as estimates**, separate from confirmed counts.

**Facilitator self-report template (standard fields).** Per period: partner name; period
(start/end); setting(s) used; **distinct learners reached (confirmed)**; estimated additional
reach (flagged); region(s)/language(s); de-dup notes; optional **anonymous, aggregate** pre/post
results (no individual records); free-text outcomes note. The steward keeps these in the manual
outcomes record and publishes only de-duplicated, aggregated figures.

## Scope

**In scope.**
- A **structured curriculum**: modules with learning objectives, plain-language lesson content,
  a worked walkthrough, a **safe practice activity**, a short anonymous self-check, a facilitator
  guide (timing + teaching notes), and a slide deck — all under one content schema.
- **Multi-format output** from a single source: accessible web (offline-capable static site),
  **print-friendly PDF**, **large-print** variant, plain-language/easy-read variant, and
  facilitator slides.
- **Accessibility** to WCAG 2.2 AA **plus a senior-usability layer** (type scale, contrast,
  spacing, target size, reduced jargon, glossary, captions/transcripts for any media).
- **Safety-critical content** (scam/fraud, money, health/gov) authored to the **high-risk gate**:
  source-cited, expert-signed-off, "not advice" framed, with **jurisdiction-aware official
  reporting links** maintained as data (so they can be updated without rewriting lessons).
- **A currency model** (combats UI-rot — the plan's biggest structural risk): per-unit
  `uiSurfaces[]` + `vendorStepsUrl` (CI link-checked), per-unit `reviewByDate`/`staleAfter` (a
  scam-tactics unit ages faster than "what is a password"), and a learner-visible **"guidance last
  checked: <date>"** stamp on every step.
- **A `scamPatterns` data layer** (tactic → red-flags → official source → `verifiedDate`),
  reviewable independently of lesson prose and sourced to **FTC/IC3/CISA**, so a *new* scam
  (AI-voice "grandparent", crypto/investment, toll/text smishing) can be added — and current-year
  loss figures refreshed — **without** re-reviewing the whole module.
- **A shared `terms` data layer**: high-risk safety terms ("one-time code", "remote access") carry
  one expert-approved canonical definition reused across every module and wired into the glossary.
- **i18n framework** + ≥ 1 non-English locale + ≥ 1 plain-language/easy-read variant.
- A **provenance + expert-review log** for every unit; CI gates for citations, readability,
  accessibility, **link freshness**, and zero-telemetry.

**Out of scope (explicit).**
- Live tech support, remote device operation, or a help-desk / chat service.
- Naming, ranking, or linking to any **commercial product/vendor**; any affiliate/monetisation.
- Legal, financial, medical, or security **advice**; handling, reporting, or recovering from
  **actual fraud cases** on a learner's behalf.
- Collecting learner **PII**, accounts, analytics, or any per-learner data store.
- Step-by-step instructions that **mirror what scammers ask** (remote access, code/credential
  read-out, gift-card purchase, calling numbers from messages) — taught only as **red flags**.
- Native app-store binaries at launch (PWA/static + print only; wrappers are backlog).
- Authoritative content for languages/jurisdictions we cannot source-verify and expert-review.
- Device-/OS-specific click-by-click tutorials we cannot keep current (we teach durable concepts,
  use **abstracted/redrawn UI diagrams** that degrade gracefully, and link to the vendor's own
  current steps rather than re-document a changing UI). Optional, clearly-dated, community-maintained
  **"device packs"** (iOS/Android) are kept **out of the core** so core currency is never hostage to
  platform-specific tap sequences (backlog).

## Solution approach & architecture

**Overview.** A **content-first, static-first** project. The canonical artefact is the curriculum
in a versioned, schema-validated source format; an accessible **offline-capable PWA** is one
renderer of that source, alongside print/large-print/slides. No backend is required for learners;
the only network need is initial load and update checks. No learner data ever leaves the device.

**Components.**
- **Curriculum content store:** versioned structured units (MDX/JSON — decided by ADR #1) with
  required citation, review-status, and risk-tier fields. The schema is the contract every
  renderer and CI gate reads.
- **Accessible web renderer (PWA):** TypeScript/ESM, a lightweight a11y-friendly component layer
  (framework decided by ADR #2 — Preact/Svelte/Lit class), client-side routing, service-worker
  precache so content works **offline after first load** (a senior centre with poor wifi must
  still teach). Senior-usability defaults (large base type, high contrast, generous spacing,
  reduced-motion, a persistent text-size/contrast control) are first-class, not a theme toggle.
- **Multi-format build:** print CSS + client-side PDF for handouts; a **large-print** build
  profile; a **plain-language** variant pipeline; a **slide** export per module.
- **Reporting-links data layer:** official scam-reporting and help channels stored **as
  structured, jurisdiction-keyed data** (`region → {agency, purpose, url, verifiedDate}`), so the
  most safety-sensitive, fastest-changing facts can be reviewed and updated independently of
  lesson prose, and so a learner is shown the channel for *their* jurisdiction.
- **`scamPatterns` data layer (new):** the scam *taxonomy* drifts faster than any expert-review
  cadence, so tactics are stored as reviewable data (`{tactic, redFlags[], officialSource,
  jurisdiction?, verifiedDate}`) sourced to **FTC/IC3/CISA**, decoupled from lesson prose. A new
  scam vector or a refreshed current-year loss figure can be added by updating this layer (with the
  fraud expert confirming the *pattern*) rather than re-reviewing the whole scam module.
- **`terms` data layer (new):** safety-critical vocabulary carries one **expert-approved canonical
  definition** (`{term, definition, riskNote?}`) reused across modules and the glossary, so a
  passwords module and a scam module never define "one-time code" or "remote access" differently.
- **Currency model (new — combats UI-rot):** every unit declares `uiSurfaces[]` (the external UIs
  it depends on, e.g. `ios-settings`, `gmail-web`, `medicare-login`) and a `vendorStepsUrl`. CI
  **link-checks** `vendorStepsUrl` and every `reportingLinks` URL and **fails the build on a broken
  link** (a dead "report fraud here" link in a high-risk module is an active harm, not a cosmetic
  bug). Per-unit `reviewByDate`/`staleAfter` lets fast-ageing units (scam tactics) expire sooner
  than durable ones; units past `reviewByDate` are auto-flagged. A learner-visible **"guidance last
  checked: <date>"** stamp renders on every step as a trust signal. UI is depicted with original
  **abstracted/redrawn diagrams** (not literal screenshots) that degrade gracefully when a real UI
  shifts — solving copyright exposure, currency, *and* the lost visual scaffolding low-confidence
  learners most need, in one decision (see ADR #7).
- **i18n layer:** message catalogs + content units keyed by `(moduleId, lang, variant)`;
  build-time completeness validation; safe fallback to English; **bundled offline fonts** with the
  glyph coverage each locale needs; logical/RTL-ready layout.
- **CI gates:** lint, typecheck, unit, **axe a11y**, **readability**, **citation/provenance lint**,
  **link-freshness check** (fails on broken `vendorStepsUrl`/`reportingLinks`), **risk-tier/expert-
  signoff gate**, **no-telemetry/no-affiliate audit**, offline smoke E2E. The link-check job is
  wired to the SW forced-refresh path so a corrected high-risk unit can be pushed promptly.

**Tech stack (locked).** TypeScript, ESM, pnpm workspaces; static PWA (web app manifest +
service worker); static hosting (GitHub Pages / Netlify / Cloudflare Pages — no app server).
Testing: unit (Vitest), a11y (axe-core/pa11y), E2E incl. offline (Playwright), readability
(automated metric in CI). **License: MIT (code) / CC-BY-4.0 (content).**

**Data model (curriculum unit).**
```
CurriculumModule {
  id: string                 // e.g. "scam-awareness"
  title: localized string
  audience: tag[]            // e.g. ["beginner","low-vision","caregiver"]
  riskTier: "low" | "medium" | "high"   // drives the review gate (scam/money/health = high)
  objectives: string[]       // plain-language learning objectives
  sections: { intro, teach, walkthrough, redFlags?, practice, selfCheck, getHelp }
  reportingLinks?: ref[]      // → jurisdiction-keyed reporting-links data (high-risk modules)
  scamPatterns?: ref[]        // → scamPatterns data layer (scam module); reviewed independently
  terms?: ref[]               // → shared terms data layer (canonical safety definitions)
  uiSurfaces?: string[]       // external UIs this unit depends on (e.g. "ios-settings","gmail-web")
  vendorStepsUrl?: url        // vendor's own current steps; CI link-checked
  notAdviceFraming: boolean   // MUST be true for high-risk modules
  sources: Citation[]         // { org, title, url, retrievedDate, sourceLicense }
  claudeAssisted: boolean     // true if Claude drafted/touched the unit → reviewers scrutinise
  reviewStatus: "draft" | "in-review" | "approved"
  reviewedBy: string          // author/domain reviewer
  approvedBy: string          // MUST differ from reviewedBy (no self-approval)
  expertSignoff?: {           // REQUIRED when riskTier == "high"
    name, credential, scope, date, prNumber, commitSha
  }                           // name MUST differ from reviewedBy AND approvedBy
  reviewLogRef: string        // PR-tied, append-only review-log entry
  lastReviewed: date
  reviewByDate: date          // per-unit staleness deadline; auto-flagged when passed
  staleAfter?: duration       // optional shorter cadence for fast-ageing units (scam tactics)
  lang: string
  variant: "standard" | "plain-language" | "large-print"
  contentLicense: "CC-BY-4.0"
  contentVersion: string
}
```

**Key decisions (recorded as ADRs in M0).**
1. **Content format** (MDX vs. JSON) — decided **first**; the unit schema and renderers depend on it.
2. **UI framework** (a11y + bundle size + offline simplicity; its i18n/RTL support is a hard input).
3. **Service-worker tooling**, caching strategy, precache budget/eviction, content-version manifest.
4. **Multi-format pipeline** (print/large-print/plain-language/slides) from single source.
5. **Reporting-links data model** + the **review/refresh cadence** for jurisdiction links; the
   parallel **`scamPatterns`** and **`terms`** data models share this shape.
6. **Readability tooling + target** (metric, Grade target, hard ceiling, glossary integration).
7. **UI depiction (new): abstracted/redrawn UI diagrams vs. screenshots.** Decide for original
   schematic diagrams ("a button like this, near the top-right") over literal screenshots — the
   highest-impact unresolved content decision, because it resolves copyright exposure, currency
   (diagrams degrade gracefully when a UI shifts), *and* learner comprehension at once.
8. **Currency model (new):** `uiSurfaces`/`vendorStepsUrl` link-checking in CI, per-unit
   `reviewByDate`/`staleAfter`, and the learner-visible "last checked" stamp.

**Decision ordering.** ADR #1 (content format) lands **before** the schema and any content
authoring is finalised; until then the schema above is **provisional/format-agnostic**. TASKS.md
sequences this (schema and content tasks depend on the ADR task).

**Claude API leverage (donated lane — Claude drafts; humans and experts decide).** This is a
content project where an LLM is a force-multiplier for *drafting*, never for *deciding* on accuracy,
currency, or safety. Where Claude adds the most value (all human-verified before ship):
- **Plain-language drafting + reading-level down-levelling** to the Grade-6 target, glossary-entry
  generation, easy-read variants, and jargon pre-flagging — a tireless first-pass plain-language
  editor feeding the CI readability gate and the human plain-language reviewer.
- **Original, labelled scam-fixture drafting from authoritative sources** (FTC/IC3/CISA): given a
  source, draft *fictional* "EXAMPLE"-watermarked phishing/smishing fixtures (fake names/numbers)
  plus the red-flag breakdown — never reproducing real brand assets or real victim data.
- **Currency-triage maintenance job:** periodically *diff* a unit's prose against the live vendor
  "official steps" page and against current FTC advisories, then **flag** units whose UI references
  or scam taxonomy look stale and draft a proposed update for **human + expert** review. This is the
  operational engine behind currency-by-design.
- **Source-divergence summarisation + citation hygiene** (draft the "we link both" treatment; check
  every claim has a live, dated citation) and **translation drafting + back-translation safety-check**
  (draft only; human safety-reviewer mandatory for high modules).

**Where Claude must NOT decide (hard human/expert gates, wired as guardrails not preferences):**
accuracy/currency of any UI step or factual claim is **verified against the live vendor page by a
human — no fabricated steps, menu names, settings paths, URLs, or hotlines**; scam/fraud, money, and
health-gov guidance is **credentialed-expert-signed-off and source-grounded** (Claude may draft, only
the named expert approves — no Claude-invented reporting numbers/agencies/"what to do if scammed"
steps); reporting links and `scamPatterns`/`terms` data are **human-verified live**; accessible
pedagogy is human-certified; the **no-exploitable-behaviour** non-goal is reviewed by human + expert
*against Claude output specifically* (an LLM could "helpfully" generate exactly the wrong
instruction). Any unit Claude touched carries `claudeAssisted: true` so reviewers know to scrutinise
it; **Claude output never auto-merges**, and high-module Claude drafts carry an extra "expert must
verify" checklist.

## Data, licensing & compliance

**This section is load-bearing for a project that handles fraud and money guidance. Be
conservative.**

**Content sources.** Curriculum guidance is **paraphrased and synthesised from authoritative
public agencies and reputable non-profits**, each cited with org, title, URL, retrieval date, and
license/terms. Examples (verify per use, choose by the learner's jurisdiction):
- **Public-domain / openly-usable (preferred):** US federal works — **FTC / consumer.ftc.gov,
  FBI IC3, CISA, FDIC/CFPB, USA.gov, Medicare.gov/HealthCare.gov** (US-gov works are generally
  public domain); other governments' open-licensed material where the licence permits reuse.
- **Reputable but copyright-protected (paraphrase + link, never copy):** **AARP, Age UK, Get Safe
  Online, eSafety (AU), Citizens Advice**, library-association materials, vendor help pages. Their
  text, images, and **logos/trademarks are not freely reusable** — we link, we do not embed.

**Licensing rigor (critical).**
- **Our outputs:** code under **MIT**; content under **CC-BY-4.0**.
- **Source reuse:** verify each source's terms before reuse. **Default stance: paraphrase in our
  own plain words and cite; never copy verbatim; never reproduce third-party logos, screenshots
  of copyrighted UIs, brand marks, or agency seals** (an agency seal can falsely imply official
  endorsement — a legal *and* trust risk). Where a licence is unclear or restrictive, **link out**
  rather than embed. Provenance and licence of every source are recorded in the unit and a
  provenance log.
- **Scam examples & screenshots:** illustrative phishing emails/texts/sites are **original,
  clearly-labelled fictional fixtures** (fake names, fake numbers, "EXAMPLE" watermark) — we do
  **not** reproduce real scam messages that may contain copyrighted brand assets or real victims'
  data, and we do **not** reproduce real company branding to depict a "fake bank email."
- **UI depiction (abstracted diagrams, not screenshots):** device/app UIs are shown as original
  **redrawn/abstracted diagrams**, never literal screenshots of copyrighted UIs. This is both a
  licence stance (no third-party UI imagery) and a currency stance (a schematic "a button near the
  top-right" survives a vendor redesign that would dead a screenshot). See ADR #7; legal review
  covers the abstracted-diagram stance alongside fixtures and seals.
- **Translations / plain-language variants:** derivatives under the same source-licence rules;
  reviewed for **accuracy and safety meaning**, not just fluency (see Quality gates).

**Source-divergence precedence (when official sources conflict).** Reporting steps and fraud
guidance differ by jurisdiction and sometimes conflict. Rule: **(1) the agency with jurisdiction
over the learner's region wins** for that region; **(2) for global/no-region content, prefer the
relevant national consumer-protection / law-enforcement body and state it is region-dependent;
(3) where credible sources still materially disagree on a safety action, state the divergence and
link both rather than averaging.** Material divergences and the chosen precedence are recorded in
the unit's review-log entry.

**Privacy / PII stance.** **Zero PII.** No accounts, no analytics, no telemetry, no third-party
scripts, no cookies beyond what the service worker needs. Any practice activity runs **entirely
on-device** and uses **safe fixtures only** — **learners are never asked to enter real passwords,
one-time codes, card numbers, or account details**, and no entered text is transmitted or stored
off-device. Pilot pre/post instruments are **anonymous and aggregate**; no individual learner
record is created. Enforced and audited in CI (no network egress in learner flows; manifest/script
audit; affiliate-link audit).

**Attribution & endorsement.** Source agencies are credited per unit and in a credits page. We
**never imply endorsement** by any agency or company we cite unless they have explicitly endorsed
the curriculum, and we carry a standing disclaimer that the curriculum is **not an official
product of any agency** unless a named partner endorses it.

## Quality, review & risk gates

**Risk tier: medium overall, with a HIGH-risk sub-tier for safety-critical modules.** This split
is binding.

- **Low/medium modules** (device basics, getting online, communication, accounts, online-safety
  fundamentals, glossary): domain-accuracy review against cited sources + accessibility +
  readability gates.
- **HIGH modules — scam/fraud awareness, money & shopping online, health/government services
  online: a credentialed expert MUST sign off before ship.** No expert sign-off → the module
  **cannot merge or ship**, enforced by the risk-tier CI gate (a `riskTier: "high"` unit without a
  complete `expertSignoff` block fails the build).

**Credentialed-expert bar (high modules).**
- **Scam/fraud:** a current/former **fraud-prevention, consumer-protection, or elder-protection
  professional** (e.g. consumer-protection agency staff, certified fraud examiner, AARP Fraud
  Watch / Area-Agency-on-Aging adult-protective background, or law-enforcement consumer-fraud
  unit).
- **Money & shopping online:** an **accredited financial counsellor (AFC) or equivalent**;
  content stays product-neutral and orientation-level (not financial advice).
- **Health/government services online:** a **licensed clinician or qualified health-literacy
  professional**; content stays orientation-level (not medical advice).
- Each expert's name, **credential, scope, and date** are recorded in the PR-tied review log. The
  **expert may not double as the editorial approver**: `expertSignoff.name` MUST differ from both
  `reviewedBy` and `approvedBy` (CI-asserted), closing a self-approval path.

**De-risking the expert dependency (this is the project's true critical path).** All three high
modules — the entire differentiated value — are blocked on credentialed experts who do not yet
exist, and the maintainer/steward are TBD. "Pursue early" is necessary but insufficient. Two
concrete mitigations make the ask small and the supply institutional:
- **A bounded expert-review rubric/checklist** is pre-written so a credentialed sign-off is a
  ~2-hour, well-scoped task (verify claims against sources, confirm "not advice" framing, confirm
  zero exploitable-behaviour instructions, confirm reporting links/scam patterns) rather than an
  open-ended editorial commitment — lowering the volunteer ask.
- **Institutional expert pipelines** are targeted instead of hoping for an individual: **AARP Fraud
  Watch Network** and **state Adult Protective Services** (fraud/elder-protection), **ACFE**
  (certified fraud examiners), **AFCPE** (accredited financial counsellors), and health-literacy
  organisations (clinical/health-gov). The `scamPatterns` layer also shrinks the recurring ask: a
  new tactic is a pattern-level confirmation, not a whole-module re-review.

**Required reviews before a deed is "done".**
- **Code/site tasks:** maintainer code review + CI green (lint, typecheck, unit, **axe a11y**,
  offline E2E, **no-telemetry/no-affiliate audit**). Accessibility regressions block merge.
- **All content tasks:** every claim verified against cited sources; **author ≠ approver** (no
  self-approval — `reviewedBy` and `approvedBy` are distinct people); **readability gate** passed
  (~Grade 6 target, Grade 8 hard ceiling, jargon glossed) **paired with a human plain-language +
  glossary-coverage check** (the automated metric rewards short words and can pass jargon-dense
  text, so a human confirms genuine plainness and that every flagged term is glossed via the shared
  `terms` layer); accessibility checklist passed; **link-freshness check green** (no broken
  `vendorStepsUrl`/`reportingLinks`); a **PR-tied, append-only review-log entry** written (PR #,
  commit SHA, `contentVersion`, reviewer + approver + (for high) expert, sources checked, divergence
  decisions).
- **High modules additionally:** credentialed-expert sign-off recorded; **"informational, not a
  substitute for professional advice/care/training" framing present**; **jurisdiction-aware
  official reporting links** verified current; `scamPatterns` entries verified live against
  FTC/IC3/CISA; **no exploitable-behaviour instructions** present (reviewed against the non-goals
  guardrail). The **scam-recognition pre/post quiz is itself high-risk content** (a wrong answer
  mis-teaches a fraud-targeted learner) and passes the same expert gate.
- **Accessibility:** automated checks **plus** a **manual assistive-technology audit** on a
  defined matrix — NVDA + Firefox/Win, JAWS + Chrome/Win, VoiceOver + Safari/macOS·iOS, TalkBack +
  Chrome/Android, plus keyboard-only per desktop browser — signed off by a qualified accessibility
  reviewer (daily AT users preferred), before each milestone exit and each production release, with
  regression passes on navigation/focus/interaction changes. **Senior-usability checklist** (type
  scale, contrast, target size, plain language, glossary coverage, print/large-print fidelity) is
  audited alongside, and now also covers: **(a)** the **print and large-print outputs themselves**
  tested for accessibility (reflow, paper contrast, font embedding) since paper artefacts are
  first-class, not just the web renderer; **(b)** a **"no time-limited or precision-dependent
  interaction"** rule for practice activities (large targets, no drag-only gestures, no timed
  steps — backed by WCAG 2.2 target-size and dragging-movements criteria) for dexterity/tremor; and
  **(c)** explicit **learning-science pedagogy patterns** for this cohort — "you can't break it"
  reassurance framing, errorless-learning practice, undo/escape modelling, and spaced repetition —
  to address the anxiety / fear-of-breaking-it / learned-helplessness barrier directly, not only
  via tone.
- **Translations / plain-language variants:** competent speaker **and** safety-accuracy re-check
  (for high modules, re-verified against the expert-approved source meaning). Machine-assisted
  translation of **high** modules is **barred from auto-merge**: a high-module locale unit must
  carry a populated human safety-reviewer field or CI fails.

**Definition of Shipped (project-level).** A deployed, accessible, offline-capable, openly-licensed
curriculum that: (1) passes WCAG 2.2 AA + senior-usability + readability gates, (2) ships only
source-cited, review-passed content within scope, (3) has **credentialed-expert sign-off on every
high-risk module**, (4) collects **no PII/telemetry and carries no affiliate links**, (5) has been
**piloted with real learners** showing confidence and scam-recognition gains, and (6) is
**adopted/endorsed by a named partner** (library/senior-centre/AAA-type body) in that community's
language(s). Until a partner is secured, (6) is **outstanding**.

**"Publicly Shipped (no partner)" success state.** Criteria (1)–(5) can be met without a partner.
If, by a **decision point 6 months after the M3 build is production-ready**, no partner is secured,
the steward + Hee-Lee Oss governance may declare **"Publicly Shipped (generic public good)"** — deployed,
announced, and distributed directly and via community channels, outcomes tracked by best-effort
self-report. This is a recognised, honest success state; a later partner endorsement *upgrades*
the status rather than gating launch.

## Roadmap & milestones

Phased; each phase has measurable exit criteria. M0 is a thin cold-start foundation.

- **M0 — Foundation & cold-start (thin slice).**
  Goal: the content schema + CI guardrails + an accessible offline site skeleton + one low-risk
  sample module.
  Exit criteria: **ADR #1 (content format) recorded before** the schema is finalised; ADRs for UI
  framework, SW tooling, multi-format pipeline, reporting-links model, readability tooling, **the
  abstracted-UI-diagram decision (ADR #7), and the currency model (ADR #8)** recorded; content-unit
  schema + provenance/review-log defined (incl. `riskTier`, `expertSignoff`, `notAdviceFraming`,
  **`uiSurfaces`, `vendorStepsUrl`, `reviewByDate`/`staleAfter`, `claudeAssisted`**, and refs to the
  `scamPatterns`/`terms` data layers); installable PWA loads **fully offline after first visit** and
  renders a **"guidance last checked" stamp**; CI runs
  lint/type/unit/**axe**/**readability**/**citation lint**/**link-freshness check**/**risk-tier
  gate**/**no-telemetry+affiliate audit** + offline smoke E2E; one **low-risk** module (Device
  Basics) renders from the schema, source-cited and review-passed.

- **M1 — Core curriculum & accessibility hardening (low/medium modules).**
  Goal: the everyday-confidence modules — getting online, communication, accounts & passwords,
  online-safety fundamentals — plus facilitator guides, print + large-print output, and a glossary,
  all AA-accessible and at target readability.
  Exit criteria: ≥ 5 low/medium modules content-complete and review-passed; WCAG 2.2 AA + manual AT
  audit + senior-usability checklist (incl. **print/large-print accessibility**, **no
  time-limited/precision-dependent interaction**, and **learning-science pedagogy patterns**) pass
  with 0 critical axe issues; readability gate green **+ human plain-language/glossary check**;
  shared `terms` data layer live with canonical safety definitions; abstracted UI diagrams in use;
  facilitator guide + slide deck + print + large-print generated per module; glossary live.

- **M2 — Safety-critical modules & expert-review gate (HIGH risk).**
  Goal: scam/fraud awareness, money/shopping online, and health/government services online — each
  expert-signed-off, "not advice"-framed, with jurisdiction-aware reporting links.
  Exit criteria: the **credentialed expert reviewer(s) secured** (via the institutional pipeline)
  and a documented **bounded expert-review rubric/checklist** in place; all three high modules pass
  the **risk-tier CI gate** (no merge without complete `expertSignoff`, with `expertSignoff.name`
  distinct from author/approver); reporting-links **and `scamPatterns`** data layers live and
  verified for ≥ 1 jurisdiction (link-freshness green); every high module carries "not advice"
  framing and **zero exploitable-behaviour instructions** (reviewed); the **scam-recognition quiz is
  expert-gated**; scam fixtures are original, labelled, non-infringing.

- **M3 — i18n, plain-language & easy-read variants.**
  Goal: i18n framework + ≥ 1 non-English locale + ≥ 1 plain-language/easy-read variant + captioned
  video scripts.
  Exit criteria: i18n framework with build-time completeness check; ≥ 1 non-English locale complete
  for UI + core modules with safe fallback; ≥ 1 plain-language/easy-read variant of the scam module;
  any media has transcripts/captions; high-module translations re-verified for safety meaning.

- **M4 — Pilot, partner adoption & outcomes.**
  Goal: secure a partner, run a facilitated pilot with anonymous pre/post measurement, deploy, and
  stand up outcomes + re-review cadence — meeting the full Definition of Shipped.
  Exit criteria: **named partner endorsement/adoption on file**; a facilitated pilot run with
  anonymous pre/post showing confidence + scam-recognition gains toward targets; production build
  deployed (HTTPS, versioned cache); outcomes self-report process + content re-review cadence (incl.
  reporting-link freshness, a committed **currency SLA** per surface, and **auto-flagging of units
  past `reviewByDate`**) operational; a **Claude-assisted currency-triage maintenance job** (fetch
  vendor/FTC pages, diff, flag, draft updates for human + expert review) stood up; content
  structured so a **non-expert volunteer can refresh a vendor link or scam pattern** without
  reopening the whole module.

Dependencies: M1 depends on M0 (schema + skeleton). M2 depends on M1 (stable content patterns) **and
on securing the credentialed expert(s)** (start in parallel in M1). M3 depends on M1/M2 (stable
content to localise). M4 depends on M3 (multilingual/plain-language base) and on the **partner being
secured** (start in parallel from M1).

## Work breakdown

The itemized, schema-mapped backlog lives in **TASKS.md**, organised by the M0–M4 milestones above.
Each task maps to a Hee-Lee Oss Task JSON (see schema), is sized, risk-tagged, names a reviewer, and
ships with `verifiedNeed = false` / `requestor = "TBD"` until a partner is secured. TASKS.md also
includes acceptance criteria for the key tasks per milestone, milestone Definitions of Done, a
backlog, and a complete example Task JSON.

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns repo, roadmap, releases, and review standards.
- **Code reviewers:** rotation of TS/PWA-competent contributors; ≥ 1 approval + CI green to merge.
- **Content reviewers:** contributors with adult-education / digital-inclusion knowledge; verify
  claims against sources, readability, and scope.
- **Credentialed expert reviewers (HIGH modules):** fraud/consumer-protection professional
  (scam/fraud), accredited financial counsellor (money), licensed clinician / health-literacy
  professional (health/gov). **TO BE SECURED.** No high module ships without the relevant sign-off.
- **Accessibility reviewer:** contributor competent with assistive tech; runs manual audits + the
  senior-usability checklist.
- **Translation/plain-language reviewers:** competent speaker per locale + safety-accuracy re-check.
- **Steward (last-mile owner): TBD** — owns deployment, the partner relationship, the pilot, and
  outcomes tracking.
- **Partner / requestor: TO BE SECURED** — a named library/senior-centre/AAA-type body confirming
  need, segment, region, language, and ultimately endorsing/adopting.
- **Hee-Lee Oss governance/board:** arbitrates edge cases and the medium-vs-high risk-tier calls per the
  good-deed definition.

## Dependencies & integrations

- **External content sources (read-only, licence-checked):** FTC/consumer.ftc.gov, FBI IC3, CISA,
  CFPB/FDIC, USA.gov, Medicare.gov; AARP, Age UK, Get Safe Online, eSafety, Citizens Advice (link
  only, paraphrase). Jurisdiction-appropriate equivalents per target region.
- **Tooling/libraries:** PWA/service-worker tooling (e.g. Workbox), UI framework (TBD), i18n
  library, client PDF/print, readability metric library, test stack (Vitest, Playwright,
  axe-core/pa11y).
- **Hosting:** static host (GitHub Pages / Netlify / Cloudflare Pages) — no app server.
- **Hee-Lee Oss pieces:** Task schema (`packages/schema`), CLI workspace prep / PR flow (donated lane),
  good-deed definition & risk-tier governance, expert sign-off process.
- **Human/expert dependency (gating, non-software):** the **credentialed expert reviewers** and a
  **partner org** are the critical-path non-code dependencies. Secure early via **institutional
  pipelines** (AARP Fraud Watch Network, state Adult Protective Services, ACFE, AFCPE,
  health-literacy organisations) rather than hoping for an individual, backed by a **bounded ~2-hour
  review rubric** to lower the ask.

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Inaccurate scam/fraud or money/health guidance causes financial or personal harm | Medium | High | HIGH risk-tier gate: credentialed-expert sign-off mandatory before ship (CI-enforced); source-cited; "not advice" framing; jurisdiction-aware official reporting links | Expert reviewer |
| Curriculum inadvertently teaches behaviour scammers exploit (remote access, code read-out, gift cards) | Medium | High | Explicit non-goal + review checklist; taught only as red flags; safe fixtures; learners never enter real credentials; expert + maintainer review against the guardrail | Maintainer + expert |
| Copyright/trademark misuse (agency seals, brand logos, real scam screenshots, AARP/Age-UK text) | Medium | High | Paraphrase + cite, never copy verbatim or reuse logos/seals; original labelled fixtures only; "link, don't embed"; provenance log; legal-stance check | Maintainer |
| Reporting links / scam tactics go stale (channels change, new scams emerge) | High | High | Reporting links **and a separate `scamPatterns` layer** stored as reviewable data with `verifiedDate`; **CI link-freshness check fails the build on a broken URL**; new tactics added at the pattern level without whole-module re-review; **Claude-assisted currency-triage** flags drift; committed currency SLA | Steward |
| **UI-rot: lesson UI references/screenshots go stale on vendor release cycles** | High | High | Durable concepts + **abstracted UI diagrams** (degrade gracefully) + dated `vendorStepsUrl` (CI link-checked) + per-unit `reviewByDate`/`staleAfter` + visible "last checked" stamp; currency-triage diff job; device-specific steps kept out of core (optional device packs) | Content reviewer |
| No partner / no credentialed expert secured (need + high modules blocked) | Medium | High | Pursue both early in parallel; **bounded ~2-hour review rubric + institutional expert pipelines (AARP Fraud Watch, state APS, ACFE, AFCPE, health-literacy orgs)** to make the ask small and the supply non-individual; high modules simply do not ship until an expert is secured; 6-month-post-M3 "Publicly Shipped (generic)" decision point so finished low/medium work isn't stranded | Steward |
| Content patronises or frightens older adults (ageist tone, fear-mongering) | Medium | Medium | Tone guide; dignity-first review criterion; involve older-adult reviewers; calm/respectful as a hard content rule | Content reviewer |
| Accessibility/senior-usability regressions slip in | Medium | High | a11y + readability gates block merge; manual AT audits; senior-usability checklist; AA as hard requirement | A11y reviewer |
| Content drifts from updated official guidance | High | Medium | Change-detection (not just calendar): per-unit `reviewByDate` auto-flagging + currency-triage diff job + link-freshness CI, on top of `lastReviewed`; provenance flags age; **self-service refresh so a non-expert volunteer can update a link/pattern** | Content reviewer |
| Maintenance burden exceeds volunteer capacity (decaying corpus, TBD maintainer/steward) | High | High | Make staleness **visible and self-service** (auto-flag, CI-fail broken links, non-expert-refreshable data layers); pursue an **institutional long-term home** (library association / Age-UK-type body) as owner, not just adopter | Steward |
| Translation introduces safety errors in high modules | Medium | High | Safety-accuracy re-check vs. expert-approved meaning, not just fluency; competent speaker + reviewer pair | Translation reviewer |
| Hostile fork implies false agency/official endorsement | Low | Medium | Standing "not an official agency product" disclaimer; no seals/logos; CC-BY attribution + branding terms | Maintainer |
| Scope creep (tech support, product recs, advice, native apps) | Medium | Medium | Explicit non-goals; backlog gate; governance review | Maintainer |
| Maintainer/steward bandwidth, bus factor | Medium | Medium | Reviewer rotation, documented process, MIT/CC-BY low lock-in | Maintainer |

## Security & privacy

**Threat surface.** A static, no-backend, no-PII curriculum site has a small attack surface.
Principal concerns: (1) supply-chain risk in dependencies, (2) service-worker cache poisoning /
stale safety content, (3) third-party script/tracker/affiliate creep, (4) hostile forks implying
official endorsement, (5) the special duty of care toward a **fraud-targeted, vulnerable
population** — the content itself must not become an attack vector.

**Controls.**
- **No secrets** in the app; nothing to leak (no API keys/tokens/credentials in code, logs, or
  receipts, per Hee-Lee Oss rule). Static hosting only.
- **No telemetry / no PII / no affiliate links:** defense in depth — (1) strict CSP with
  **`connect-src 'none'`** plus locked-down `script-src`/`img-src`/`font-src 'self'`; (2) a
  **runtime network-interception E2E** that exercises every learner flow and **fails the build on
  any unexpected outbound request**; (3) a static CI audit for trackers/analytics/PII fields **and
  affiliate/outbound-commercial links**. Practice activities run on-device with **safe fixtures
  only** and never transmit or store entered text.
- **Supply chain:** pinned/locked deps (pnpm lockfile), dependency review, minimal deps, SRI where
  applicable, CI dependency audit.
- **Service-worker hygiene:** scoped SW, integrity-checked precache, explicit versioning + update
  flow; **safety-content correction path** that can purge and force-refresh a corrected high-risk
  unit so a learner is never stuck on stale fraud/reporting guidance; HTTPS-only.
- **Content integrity & duty of care:** all guidance source-cited, review-gated, and (for high
  modules) expert-signed-off; the **no-exploitable-behaviour** rule is a security control, not just
  an editorial one; original labelled scam fixtures avoid reproducing real malicious payloads.
- **Abuse/misuse:** prominent "not an official agency product unless a named partner endorses it"
  disclaimer; no agency seals/brand logos; CC-BY attribution + branding terms documented.

## Sustainability & maintenance

- **Ownership after delivery:** the **maintainer** owns code/releases; the **steward** owns
  deployment, the partner relationship, the pilot, and outcomes. Both **TBD**; named before M4.
- **Content & reporting-link freshness (change-detection, not just calendar):** units carry
  `lastReviewed` **and a per-unit `reviewByDate`/`staleAfter`** that auto-flags when passed; CI
  **link-checks** `vendorStepsUrl`/`reportingLinks` and fails on a broken URL; a **Claude-assisted
  currency-triage job** periodically diffs unit prose against live vendor "official steps" pages and
  current FTC/IC3 advisories and drafts proposed updates for human + expert review. **Jurisdiction
  reporting links and `scamPatterns` are re-verified on a shorter cadence** (most safety-critical,
  fastest-changing). A committed **currency SLA** names the cadence per surface (reporting links /
  scam patterns / UI steps) and who is accountable.
- **Make staleness self-service (the key bus-factor lever):** content is structured so a
  **non-expert volunteer** can refresh a vendor link or add a `scamPatterns` entry **without**
  reopening the whole module — decoupling routine upkeep from scarce expert/maintainer time.
- **Institutional long-term home:** given a decay-prone corpus and TBD maintainer/steward, the
  eventual owner should be an **institution** (library association / Age-UK-type body), not a lone
  maintainer — pursued alongside the partner search (Open question).
- **Outcomes tracking:** no telemetry, so outcomes (adoption, reach, anonymous pre/post results)
  are tracked via **facilitator self-report** and a manual record of endorsements/MOUs.
- **Low lock-in:** MIT/CC-BY, static hosting, standard web tech — forkable and cheap to run.

## Adjacent opportunities

The architecture here generalises well beyond seniors; these are extraction and reuse opportunities,
not scope creep (they stay in the backlog / sibling projects).

- **Reusable "how-to-guide engine with currency-tracking" (highest-leverage extraction):** the
  content schema + multi-format build (web/print/large-print/slides) + readability gate +
  citation/provenance lint + **the currency layer (`uiSurfaces`, dated vendor links, CI
  link-checking, staleness flags) + jurisdiction-keyed data layer** is a generic *accessible,
  openly-licensed, expert-gated, currency-tracked civic how-to platform* — not senior-specific. Most
  Hee-Lee Oss public-good content projects need exactly this.
- **Ties to sibling projects:** **media-literacy-curriculum** (scam/disinformation overlap —
  impersonation, deepfakes; shares the readability/a11y/citation/expert-gate pattern and the
  fixtures); **know-your-rights** (same high-risk "not advice" + jurisdiction-keyed-data +
  expert-sign-off architecture; reporting-links layer generalises to legal-aid channels);
  **benefits-navigator** (same orientation-not-advice, jurisdiction-portable official links,
  plain-language, and currency-tracking needs — benefit portals change constantly; the health-gov
  module already overlaps); **fact-check-toolkit** (shares source-divergence precedence,
  citation/provenance lint, and the Claude-assisted currency-triage pattern).
- **MCP server opportunity:** an **"authoritative-source currency & citation" MCP server** exposing
  tools like `check_link_freshness`, `fetch_official_steps(vendor, surface)`,
  `latest_scam_advisories(jurisdiction)`, `verify_reporting_channel(region)` — used by the
  maintenance/triage agent across all of the above to keep how-to guidance current and citations
  live. This is the shared infrastructure that makes "currency-by-design" cheap to operate and the
  clearest cross-project Claude leverage point.
- **Perpendicular variants:** a **facilitator-training mini-track** (teach the volunteer how to
  teach) and the already-backlogged **caregiver-tailored variant** — both reuse the same corpus with
  a different framing layer.

## Open questions

1. **Partner org:** Which named library/senior-centre/AAA-type body confirms the need and adopts?
   No partner is secured — a human decision is required before the full Definition of Shipped.
2. **Credentialed experts:** Who are the fraud/consumer-protection, financial-counsellor, and
   clinical/health-literacy reviewers? **High modules cannot ship without them** — secure early.
3. **Priority jurisdiction(s) & reporting channels:** Which country/region first (drives reporting
   links, scam taxonomy, and money/health/gov specifics)? Provisionally US-first; partner may set.
4. **Priority learner segment:** beginners broadly, or a specific group (low-vision, caregivers,
   ESL)? Should be partner-driven.
5. **First non-English locale & easy-read variant:** language TBD with partner; plain-language/
   easy-read variant of the scam module is prioritised regardless.
6. **Device/OS coverage:** how deep to go on platform-specific steps vs. durable concepts + links
   (we lean toward concepts to stay current); abstracted UI diagrams + optional out-of-core device
   packs are the proposed resolution (ADR #7).
7. **Legal review:** do we need a one-time legal check of our paraphrase/citation/fixture **and
   abstracted-UI-diagram** stance (agency seals, brand depiction in scam examples)?
8. **Hosting/deployment target** and who operates it (steward).
9. **Abstracted diagrams vs. screenshots (ADR #7):** the highest-impact unresolved *content*
   decision — affects copyright exposure, currency, and learner comprehension at once.
10. **Is any competitor actually relicensable?** Confirm **DigitalLearn's** reuse terms — if it is
    CC-licensed, partnering/remixing may beat rebuilding; if not (current research could not confirm
    an open license — treat as "free to use, not confirmed free to fork"), the open-license
    differentiator is even stronger.
11. **Jurisdiction-first vs. portable-from-day-one:** is portability worth the added schema cost now
    vs. US-first then generalise? The data-layer design implies portability is cheap — validate
    early.
12. **Institutional expert pipeline:** can AARP Fraud Watch / state APS / ACFE / AFCPE /
    health-literacy orgs supply reviewers, given the project's entire high-risk value is blocked on
    them?
13. **Long-term institutional owner:** given the decay-prone corpus and TBD maintainer/steward,
    should the eventual home be a library association / Age-UK-type body rather than a lone
    maintainer?
14. **Partner *with* rather than compete?** Cyber-Seniors / EveryoneOn / libraries solve *delivery*
    and *access*; this project solves *open accessible content* — the complementary fit suggests
    distribution partnerships over competition.
15. **Currency SLA:** what is the committed re-verify cadence for (a) reporting links, (b) scam
    patterns, (c) UI steps, and who is accountable when the maintainer is volunteer/TBD?

## References

- Hee-Lee Oss work rules — `C:\code\hee-lee-oss\CLAUDE.md`
- Good-deed definition & risk tiers — `C:\code\hee-lee-oss\docs\good-deed-definition.md`
- Task schema — `C:\code\hee-lee-oss\packages\schema\src\schemas.ts`
- Portfolio roadmap (project entry: Track 6, `digital-literacy-seniors`) — `C:\code\hee-lee-oss\planning\ROADMAP.md`
- Planning spec — `PLAN_SPEC.md`
- Authoritative content sources (licence-checked per use): FTC / consumer.ftc.gov, FBI IC3, CISA,
  CFPB/FDIC, USA.gov, Medicare.gov (US-gov, public domain); AARP, Age UK, Get Safe Online, eSafety,
  Citizens Advice (paraphrase + link; copyright/trademark respected); jurisdiction equivalents.
- WCAG 2.2 AA (W3C Web Content Accessibility Guidelines); W3C "Older Users and Web Accessibility"
  (combined age-related vision/dexterity/cognition needs map onto WCAG 2.2 criteria).
- Competitive & improvement analysis — `COMPETITIVE-ANALYSIS.md` (source of the v0.2 merge;
  competitor licensing, FTC/IC3 loss figures, and currency/scam-pattern findings cited there).

---

## Appendix A — Improvements applied

The following 25 improvements were identified against the first draft and **applied** to this
document and to TASKS.md. They are listed so a reviewer can see what was strengthened and why.

1. **Per-module risk split made binding.** Separated a `high` sub-tier (scam/fraud, money,
   health/gov) from the medium baseline and wired it to a **CI risk-tier gate** that blocks merge
   of any `high` unit lacking a complete `expertSignoff` block — not just prose.
2. **Credentialed-expert bar specified per domain** (fraud/consumer-protection; accredited
   financial counsellor; licensed clinician/health-literacy), with name/credential/scope/date
   recorded in the review log — instead of a vague "expert review."
3. **"Not advice" framing made a schema field** (`notAdviceFraming`) and a hard acceptance
   criterion for every high module, rather than an editorial nicety.
4. **No-exploitable-behaviour guardrail elevated to a security control** with a review checklist:
   the curriculum must never instruct the actions scammers ask for (remote access, code read-out,
   gift cards, calling numbers from messages); taught only as red flags.
5. **"Never enter real credentials" rule** added to all practice activities; activities use
   labelled safe fixtures, on-device only, no transmission/storage.
6. **Reporting channels modelled as jurisdiction-keyed data** (`region → {agency, purpose, url,
   verifiedDate}`) so the most safety-critical, fastest-changing facts are reviewed and refreshed
   independently of lesson prose and shown for the learner's region.
7. **Scam-example fixtures specified as original, labelled, non-infringing** — explicitly
   forbidding reproduction of real scam messages, real brand logos, and agency seals (legal +
   false-endorsement risk).
8. **Readability promoted to a CI gate** (~Grade 6 target, Grade 8 hard ceiling, jargon glossed) —
   a measurable accessibility requirement specific to older-adult learners.
9. **Senior-usability layer added on top of WCAG 2.2 AA** (large default type, contrast, target
   size, spacing, persistent text-size/contrast control, glossary) with its own audited checklist.
10. **Multi-format output made first-class** (web + print + **large-print** + plain-language +
    facilitator slides) from a single source, recognising many learners use paper.
11. **Facilitator-readiness baked into the unit schema** (objectives, timing, teaching notes,
    activity, slide deck) so a volunteer can teach with no prep — matching the real delivery model.
12. **Outcome metrics changed to genuine learning outcomes** — confidence gain and **scam-
    recognition gain** via anonymous pre/post in a pilot — replacing vanity metrics.
13. **Pilot added as an explicit milestone (M4)** so effectiveness is demonstrated, not assumed,
    before claiming "delivered."
14. **Anonymity of pre/post instruments enforced** (aggregate only, no individual records) to
    protect a vulnerable population while still measuring impact.
15. **Affiliate/commercial-link audit added to CI** alongside the no-telemetry/no-PII audit —
    product-neutrality is enforced, not promised.
16. **Source-divergence precedence rule** added for conflicting jurisdictional fraud/reporting
    guidance (jurisdiction wins; state and link both where they still disagree).
17. **Dignity-first tone made a review criterion** with an explicit anti-ageist, anti-fear-mongering
    rule and older-adult reviewers in the loop.
18. **Decision ordering fixed** so the content-format ADR (#1) lands before the schema and any
    authoring; schema is provisional until then (mirrored as a dependency in TASKS.md).
19. **Caregiver beneficiary segment** added (family members helping a relative) plus a backlog
    caregiver-tailored track, since much last-mile help is informal.
20. **Stale-content handling split by criticality** — reporting links re-verified on a *shorter*
    cadence than general content, with a service-worker forced-refresh path for corrected high units.
21. **Device-/OS-specific tutorials scoped out** in favour of durable concepts + links to the
    vendor's current steps, so the curriculum doesn't rot every OS update.
22. **"Publicly Shipped (generic public good)" success state** added with a 6-month-post-M3
    decision point so finished low/medium work isn't stranded waiting on a partner.
23. **Expert-sign-off and partner pursuits moved onto the critical path** (start in M1, in
    parallel) since both are slow, gating, non-code dependencies.
24. **Translations of high modules require safety-accuracy re-check against the expert-approved
    meaning**, not just fluency — closing a path for localisation to reintroduce harm.
25. **Legal-review open question added** for the paraphrase/citation/fixture stance (agency seals,
    brand depiction in scam examples), flagged as a human decision.

## Review sign-off

**Completeness.** All 17 required H2 sections from `PLAN_SPEC.md` are present and ordered:
Executive summary; Problem & beneficiaries; Goals and non-goals; Success metrics (outcomes);
Scope; Solution approach & architecture; Data, licensing & compliance; Quality, review & risk
gates; Roadmap & milestones; Work breakdown; Governance, roles & stakeholders; Dependencies &
integrations; Risks & mitigations; Security & privacy; Sustainability & maintenance; Open
questions; References. **v0.2 adds two strategy sections — Competitive landscape & differentiation
(after Problem & beneficiaries) and Adjacent opportunities (before Open questions)** — plus
Appendix A (25 applied improvements), this sign-off, and the v0.2 changelog.

**Correctness pass (fixes applied during review).**
- Confirmed every Task in TASKS.md carries `verifiedNeed = false` and `requestor = "TBD"` (no
  partner secured) and that the example Task JSON validates against `taskSchema` (all required
  fields present; enum values legal; `lane = "donated"` so no `fundedBudgetUsd` is required).
- Confirmed the risk-tier split is consistent between PLAN and TASKS: scam/fraud, money, and
  health/gov modules are `riskTier: "high"` and depend on the expert-reviewer task.
- Confirmed guardrail coverage for this risk tier: licence/provenance (open/PD/CC, paraphrase +
  cite, no logos/seals), privacy/PII (zero learner data, safe fixtures, no real credentials), and
  the **mandatory credentialed-expert gate + "not advice" framing** for high modules.
- Confirmed no for-profit primary benefit and product-neutrality (no vendor recs, no affiliate
  links — CI-audited).

**Residual items requiring a human decision (not blockers for M0–M2 foundation work):** secure a
named partner org; secure the three credentialed expert reviewers (gates all high modules); choose
the priority jurisdiction and first locale; commission the one-time legal review of the
fixture/citation stance. Tracked in *Open questions* and as TASKS `dls-expert-014` and
`dls-partner-020`.

**Status:** Draft v0.2.0 — competitive analysis merged; ready for maintainer and Hee-Lee Oss-governance review.

## Changelog — v0.2 (analysis merged)

This version merges the findings of `COMPETITIVE-ANALYSIS.md` (analyst pass against v0.1.0) into the
plan. v0.1.0 structure, guardrails, vision, and valid content are preserved; changes are additive
and surgical. Guardrails were strengthened, never weakened.

**Concrete fixes applied (from the correctness review).**
- **Currency / UI-rot under-engineering fixed (the analysis's #1 structural risk).** Replaced the
  calendar-only `lastReviewed` + "annual re-review" with **change-detection**: per-unit
  `uiSurfaces[]` + `vendorStepsUrl`, **CI link-freshness check that fails the build on a broken
  `vendorStepsUrl`/`reportingLinks` URL** (a dead "report fraud here" link is an active harm),
  per-unit `reviewByDate`/`staleAfter` with auto-flagging, a learner-visible **"guidance last
  checked: <date>"** stamp, and **abstracted/redrawn UI diagrams** (ADR #7) over screenshots.
- **Scam accuracy: added a separately-reviewable `scamPatterns` data layer** (tactic → red-flags →
  official source → `verifiedDate`) sourced to **FTC/IC3/CISA**, so new scams (AI-voice grandparent,
  crypto, toll smishing) and current-year loss figures are added without a whole-module expert
  re-review.
- **Credentialed-expert dependency treated as the true critical path:** added a **bounded ~2-hour
  review rubric/checklist** and **institutional expert pipelines** (AARP Fraud Watch, state APS,
  ACFE, AFCPE, health-literacy orgs); asserted `expertSignoff.name ∉ {reviewedBy, approvedBy}`.
- Added a shared **`terms` data layer** (canonical expert-approved safety definitions);
  **print/large-print accessibility testing**; a **"no time-limited/precision-dependent
  interaction"** checklist item; **learning-science pedagogy patterns** (errorless practice,
  "you can't break it", undo/escape, spaced repetition); a **human plain-language + glossary-coverage
  check** paired with the automated readability metric; the **scam-recognition quiz treated as
  high-risk** (expert-gated); and a CI bar on **auto-merging machine-translated high modules**.

**Strategy integrated.**
- Added **"Competitive landscape & differentiation"** (AARP Senior Planet/OATS — copyrighted;
  Be Connected AU — Crown-copyright, country-locked; GCFGlobal/Goodwill — all-rights-reserved;
  DigitalLearn — free-to-use ≠ free-to-fork; Age UK/Google/Apple — UK-specific or vendor-interested;
  Cyber-Seniors/EveryoneOn — complementary). **Differentiator = truly open, forkable,
  jurisdiction-portable CC-BY content a library/senior-centre can translate, rebrand, host offline,
  and teach tomorrow.** Grounded the need with current FTC/IC3 figures.
- Folded **Claude API leverage** into the architecture (plain-language drafting + grade-6
  down-levelling; original labelled FTC/IC3/CISA scam fixtures; a currency-triage maintenance job
  diffing unit prose vs. live vendor "official steps" and FTC advisories) — keeping
  accuracy/currency/scam-facts **human-and-expert-verified, with no fabricated steps or URLs** and a
  `claudeAssisted` provenance flag; Claude never auto-merges.
- Folded the ten optimizations into the **Roadmap** (M0 schema/ADR/CI additions; M1 pedagogy +
  print a11y + `terms`; M2 `scamPatterns` + expert rubric + quiz gate; M4 currency-triage job +
  self-service staleness).
- Added **"Adjacent opportunities"** (reusable how-to-guide engine with currency-tracking; ties to
  media-literacy-curriculum / know-your-rights / benefits-navigator / fact-check-toolkit; an
  authoritative-source currency & citation **MCP server**; facilitator-training and caregiver
  variants).
- **Merged Open questions** (abstracted-diagram ADR; DigitalLearn relicensability;
  portable-from-day-one; institutional expert pipeline; long-term institutional owner; partner-vs-
  compete; currency SLA).

**Guardrails preserved (and strengthened):** accuracy + currency, scam/fraud accuracy, accessible
pedagogy, open license (CC-BY/MIT), plain language, zero-PII/product-neutral, the
no-exploitable-behaviour security control, and the mandatory high-risk credentialed-expert gate.
No facts were invented; competitor and loss-figure claims are carried from the cited analysis.
