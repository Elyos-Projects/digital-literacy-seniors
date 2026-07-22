# Competitive & Improvement Analysis — `digital-literacy-seniors`

_Analyst pass against `PLAN.md` v0.1.0 (2026-06-28). Lane: donated. Risk-tier: medium overall, high sub-tier for scam/money/health-gov. Web research conducted 2026-06-29; competitor claims cited inline._

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually mature for a v0.1.0 draft. All 17 spec sections are present, the per-module risk split is binding and CI-wired, the no-exploitable-behaviour guardrail is treated as a security control, privacy posture is genuinely zero-PII, and the "Publicly Shipped (generic public good)" escape hatch is honest about the unsecured partner. The 25-item Appendix A shows a real prior improvement pass. Findings below are about residual gaps, ordered by importance.

**(A) Currency / UI-rot — the plan's biggest structural risk, and it is under-engineered relative to its own stated severity.** The plan correctly scopes *out* click-by-click OS tutorials in favour of "durable concepts + link to the vendor's current steps" (Scope; Appendix #21) and stores reporting links as dated data with a shorter re-verify cadence. That is the right instinct, but it is incomplete:
- **No currency model for the lessons themselves.** `lastReviewed` + "≥ annual re-review" is a calendar trigger, not a *change-detection* trigger. Smartphone/app UIs (iOS, Android, WhatsApp, banking apps, Medicare/MyGov portals) change on vendor release cycles, not annually. There is no mechanism to learn that "Settings → Privacy" was renamed, or that a screenshot now shows a dead UI. Recommend: (i) a per-unit `uiSurfaces[]` field listing every external UI a unit depends on (e.g., `ios-settings`, `gmail-web`, `medicare-login`) plus a `vendorStepsUrl` that is *link-checked in CI*; (ii) a `staleAfter` / `reviewByDate` that can differ per unit (a scam-tactics unit ages faster than a "what is a password" unit); (iii) a visible learner-facing "guidance last checked: <date>" stamp on every step, which is itself a trust signal.
- **Version-pinning screenshots is named in the task but not solved.** Because screenshots of copyrighted UIs are (rightly) forbidden as fixtures, the plan implicitly relies on *prose* + vendor links — good for currency, but it removes the visual scaffolding low-confidence older learners most need. The unresolved tension (Open Q#6) deserves an explicit ADR: original **redrawn/abstracted UI diagrams** (schematic "a button like this, near the top-right") that degrade gracefully when the real UI shifts, rather than literal screenshots that are both a copyright risk and a currency liability. This is a content-design decision, not just legal.
- **Link rot is a safety issue here, not a cosmetic one.** A dead "report fraud here" link in a high-risk module is an active harm (a panicking scam victim hits a 404). CI should fail the build on a broken `reportingLinks` URL, and the SW forced-refresh path (already designed) should be tied to a link-check job, not just manual re-review.

**(B) Scam/fraud accuracy — strong gate design, two real gaps.** The mandatory credentialed-expert sign-off, "not advice" framing, jurisdiction-keyed reporting links, and source-divergence precedence rule are excellent and exceed every competitor's transparency. Gaps:
- **The scam *taxonomy* will drift faster than the expert-review cadence.** Fraud evolves quarterly (e.g., the FTC reports a four-fold jump in impersonation scams stealing $100k+ from older adults, and AI-voice "grandparent" scams are an emerging vector not in the plan's named list — see §2 sources). The plan lists a fixed scam set (phishing, smishing, tech-support, romance, grandparent/imposter, gift-card). Recommend a `scamPatterns` data layer (parallel to reporting-links) that catalogues tactic → red-flags → official-source, reviewable independently of lesson prose, so a *new* scam can be added without an expert re-review of the whole module — and so the curriculum can cite *current-year* FTC/IC3 loss data rather than freezing a 2026 snapshot.
- **"Expert secured" is the true critical path and the plan knows it but cannot de-risk it.** All three high modules (the project's entire differentiated value) are blocked on volunteer credentialed experts who do not yet exist (Open Q#2; risk table). For a donated-lane project with TBD maintainer/steward, this is the single highest-probability failure mode. Mitigation beyond "pursue early": pre-write a **structured expert-review rubric/checklist** so review is a 2-hour bounded task (lowers the ask), and identify *institutional* expert pipelines (AARP Fraud Watch Network, state APS, certified-fraud-examiner associations, AFCPE for financial counsellors) rather than hoping for an individual.

**(C) Accessible pedagogy for older adults — well-specified on a11y mechanics, thinner on *learning science*.** WCAG 2.2 AA + a senior-usability layer (type scale, contrast, targets, reduced motion, persistent text-size control) + manual AT matrix is genuinely best-in-class and exceeds competitors. But "accessible to older adults" is also a *pedagogy* problem the plan touches only lightly:
- **Anxiety / fear of "breaking it" / learned helplessness** is the dominant barrier for this cohort and is addressed only via "calm tone." Consider explicit pedagogical patterns: spaced repetition, "you cannot break it" reassurance framing, undo/escape modelling, and *errorless-learning* practice design — these are research-backed for older-adult tech learning and would be a differentiator.
- **Dexterity/tremor and the practice activities.** The plan forbids real-credential entry (correct) but doesn't specify that interactive practice must tolerate imprecise input (large targets, no timed interactions, no drag-only gestures). WCAG 2.2's target-size and dragging-movements criteria help, but a senior-usability checklist item for "no time-limited or precision-dependent interaction" should be explicit.
- **Reading level gate is good but blunt.** Grade-6 target / Grade-8 ceiling via an automated metric (Flesch-Kincaid etc.) is right, but these metrics reward short words/sentences and can pass jargon-dense text. Pair the automated gate with a human "plain-language + glossary coverage" check (the plan implies this; make it an explicit checklist item).

**(D) Platform-neutral vs. specific — the plan leans neutral, which is correct but creates a usability cost it under-acknowledges.** "Teach durable concepts, link to vendor steps" keeps content current and platform-fair, but older beginners often cannot translate "open your settings app" into the concrete tap sequence on *their* device. Resolve via the abstracted-diagram approach (above) plus optional, clearly-dated, community-maintainable "device packs" (iOS/Android) kept *out* of the core so core currency isn't hostage to them.

**(E) Plain language — covered (Grade-6 CI gate, glossary, easy-read variant). Minor:** ensure the glossary itself is part of the readability gate and that high-risk safety terms ("one-time code," "remote access") have consistent, expert-approved canonical definitions reused across modules (a `terms` data layer), so a scam module and a passwords module never define the same risky concept differently.

**(F) Accessibility (mechanics) — essentially complete.** The AT matrix, axe/pa11y automation, manual daily-AT-user audit, and senior-usability checklist are strong. One addition: test the **print and large-print** outputs for accessibility too (reflow, contrast on paper, font embedding) — many learners use the paper artdefacts, and the plan rightly makes them first-class, but the a11y gate is described mostly for the web renderer.

**(G) Sustainability of maintenance — honestly flagged as the chronic weakness.** TBD maintainer *and* TBD steward, volunteer experts, no funding, and a content corpus whose value *decays* (UI rot, scam drift, link rot) is a structural mismatch: this is a project that needs *ongoing* labour, not a one-time build. The plan's mitigations (annual re-review, freshness flags, MIT/CC-BY low lock-in) are necessary but not sufficient. Strongest lever: **make staleness visible and self-service** — auto-flag units past `reviewByDate`, CI-fail broken links, and design content so a *non-expert* volunteer can refresh a vendor link or add a scam pattern without re-opening the whole module. Also consider an institutional home (library association / Age-UK-type body) as the long-term owner, not just an adopter.

**Smaller correctness notes.** (i) `approvedBy ≠ reviewedBy` is enforced but for high modules also assert `expertSignoff.name ∉ {author, approver}` to prevent the expert doubling as the editorial approver. (ii) Success metric "≥1,000 learners via facilitator self-report" depends entirely on the unsecured partner — acknowledge it as aspirational under the "generic public good" path. (iii) The "scam-recognition +25pp" pre/post quiz is itself safety-critical content (a wrong quiz answer mis-teaches) and should pass the high-risk expert gate. (iv) i18n: machine-assisted translation of *high* modules must be barred from auto-merge — the plan says re-verify meaning, good; make it a CI rule that high-module locale units require a human safety-reviewer field.

---

## 2. Competitive landscape

The space is crowded with *good, free* resources — but they are overwhelmingly (a) **copyrighted / not openly relicensable**, (b) **vendor- or grant-funded** (with attendant currency and neutrality questions), and/or (c) **portal/program-shaped** rather than a forkable, expert-gated, openly-licensed corpus. That combination is the opening (see §3).

**GCFGlobal / GCF LearnFree (Goodwill Community Foundation).** 2,300+ free lessons across 200+ topics, no registration required, long-trusted by libraries. _Strengths:_ enormous breadth, plain style, library mindshare. _Weaknesses:_ **all-rights-reserved / not openly licensed** (cannot be forked, localised, or re-hosted offline by a senior centre without permission); general-audience, not senior-specific or scam-specialised; funded by Goodwill donation revenue (sustainability tied to one org). Sources: https://en.wikipedia.org/wiki/GCFGlobal.org , https://edu.gcfglobal.org/en , https://www.webjunction.org/news/webjunction/learn-free-goodwill-community-foundation.html

**AARP Senior Planet / OATS (Older Adults Technology Services from AARP).** The category leader for *older adults specifically*: 1.5M+ users/yr, live Zoom classes, physical centres, an ad-free 60+ community, AARP Fraud Watch Network behind it. _Strengths:_ senior-first pedagogy, fraud expertise, brand trust, scale, live human delivery. _Weaknesses:_ **content is AARP-copyrighted, not an openly-licensed curriculum a library can fork/translate/teach as its own**; US-centric; live-class model doesn't hand a facilitator a self-contained, offline, printable kit; AARP membership/brand gravity. Sources: https://seniorplanet.org/about , https://oats.org/senior-planet-from-aarp/ , https://help.aarp.org/s/article/what-is-oats-senior-planet , https://www.aarp.org/money/scams-fraud/older-adults-ftc-fraud-report/

**DigitalLearn.org (Public Library Association / ALA).** 20+ self-paced tutorials, English + Spanish, written at ~6th-grade level, with video/captioning; PLA has trained 19,000+ learners across 400 libraries. _Strengths:_ library-native, plain-language, bilingual, exactly the facilitator audience this project targets, AT&T-funded reach. _Weaknesses:_ basic-skills focus (light on the deep scam/fraud + money + health-gov modules); **licensing for free *reuse/relicensing* is not clearly open** (free to *use* ≠ CC-BY to fork/modify); modest module count; currency depends on PLA's own cadence. Sources: https://www.ala.org/pla/initiatives/digitalliteracy , https://www.bklynlibrary.org/online-resources/digitallearnorg , https://www.ala.org/news/2024/07/public-library-association-expands-digital-literacy-training-funding-opportunity

**Be Connected (Australian eSafety Commissioner + Good Things Foundation + DSS).** The closest model to this project's ambition: 630+ free resources, self-paced courses + webinars, 3,800+ community partner orgs, 2M+ learners, AU$42M govt funding to 2028, explicit online-safety focus. _Strengths:_ government-backed accuracy, huge community-delivery network, safety-first, sustainably funded. _Weaknesses:_ **Australia-specific** (reporting channels, Scamwatch, MyGov, jurisdiction-bound); Crown-copyright, not openly forkable/relicensable; not portable to US/UK without a rebuild — which is *precisely* the gap a jurisdiction-keyed open curriculum fills. Sources: https://beconnected.esafety.gov.au/ , https://beconnected.esafety.gov.au/about-beconnected , https://www.esafety.gov.au/newsroom/media-releases/2-million-learners-and-counting-seniors-choose-to-be-connected-online

**Age UK + Learn My Way (Good Things Foundation, UK).** Age UK step-by-step instruction guides + learner-led sessions; Learn My Way is a free skills platform used by thousands of UK "digital inclusion hubs." _Strengths:_ trusted brand, hub-delivery network, beginner-friendly, safety coverage. _Weaknesses:_ UK-specific, copyrighted, instruction-guide format prone to UI rot (Age UK guides re-document changing UIs — the exact currency trap this plan avoids). Sources: https://www.ageuk.org.uk/information-advice/work-learning/technology-internet/digital-instruction-guides/ , https://www.goodthingsfoundation.org/our-services/learn-my-way , https://www.ageuk.org.uk/our-impact/programmes/digital-skills/

**Cyber-Seniors.** Intergenerational *delivery* model (students mentor older adults; Zoom/FaceTime/safety). _Strengths:_ proven engagement, isolation-reduction, evaluated outcomes. _Weaknesses:_ it's a *volunteer program*, not a curriculum corpus — complementary, not competitive; no openly-licensed, accessible content artefact to fork. Sources: https://cyberseniors.org/about/ , https://pmc.ncbi.nlm.nih.gov/articles/PMC6184049/

**Google (Grow with Google / AARP) & Apple senior guides.** Grow with Google + a $10M AARP Foundation grant runs older-worker digital-skills workshops; Apple/Google publish accessibility + senior how-tos. _Strengths:_ authoritative for *their own* current UI (best currency on their own platform), accessibility depth. _Weaknesses:_ **vendor-interested** (steer to own ecosystem; not product-neutral), not a neutral cross-platform scam/money/health curriculum, copyrighted. Sources: https://www.cnbc.com/2022/01/26/google-aarp-team-up-to-train-older-workers-on-digital-skills.html , https://www.ncoa.org/article/using-google-search-a-simple-guide-for-older-adults/

**EveryoneOn.** National digital-inclusion nonprofit — affordable internet + low-cost devices + skills training. _Strengths:_ solves *access/affordability* (the upstream barrier). _Weaknesses:_ access-first, not a deep accessible/scam-aware curriculum — complementary (it gets people online; this project teaches them to be safe). Source: https://www.everyoneon.org/

**Grounding the need (cited, current).** FTC: older-adult reported fraud losses hit **$2.4B in 2024 (~4× the 2020 figure), with true losses estimated up to ~$82B** due to underreporting; **68% of those losses were single incidents over $100k**; impersonation scams stealing $100k+ rose four-fold. FBI IC3: **$4.885B in losses across 147,127 elder-fraud complaints in 2024 (+43% YoY)**. This validates the plan's "elders lose more than any group" premise and argues for the `scamPatterns` currency layer. Sources: https://www.aarp.org/money/scams-fraud/older-adults-ftc-fraud-report/ , https://www.cnbc.com/2025/12/13/financial-fraud-seniors-ftc.html , https://www.ftc.gov/news-events/news/press-releases/2025/08/ftc-data-show-more-four-fold-increase-reports-impersonation-scammers-stealing-tens-even-hundreds , https://www.fbi.gov/contact-us/field-offices/boston/news/fbi-highlights-growing-number-of-reported-elder-fraud-cases-ahead-of-world-elder-abuse-awareness-day

W3C accessibility grounding (older users have *combined* age-related vision/dexterity/cognition needs; WCAG 2.2 adds focus, target-size, accessible-auth, reduced-cognitive-load criteria that map directly onto this cohort): https://www.w3.org/WAI/older-users/ , https://www.w3.org/TR/WCAG22/

---

## 3. Gaps we can fill

No existing resource is simultaneously **(a) openly licensed (CC-BY, truly forkable/relicensable/translatable)**, **(b) senior-specific and accessibility-first to WCAG 2.2 AA + a senior-usability layer**, **(c) scam/fraud-deep with credentialed-expert sign-off and "not advice" framing**, **(d) jurisdiction-portable** (reporting channels as swappable data, not hard-coded to one country), **(e) facilitator-ready offline + print + large-print + slides from one source**, and **(f) zero-PII / product-neutral**. Specifically:

1. **Open license is genuinely rare.** GCFGlobal, Senior Planet/AARP, Age UK, Be Connected (Crown), Google/Apple are all copyrighted; DigitalLearn's free-to-use status is not clearly free-to-relicense. A CC-BY corpus a library/senior centre can fork, translate, brand, and host offline is the standout gap.
2. **Jurisdiction-portability.** Be Connected (AU) and Age UK (UK) are excellent but locked to one country's reporting channels. A reporting-links/scam-pattern data layer keyed by region lets one curriculum serve many jurisdictions — nobody offers this.
3. **Currency as a designed feature.** Competitors using literal screenshots / re-documented UIs rot silently. A "durable concepts + dated vendor links + abstracted diagrams + CI link-checking + visible last-checked stamp" approach is a differentiator if executed.
4. **Depth on scam + money + health-gov with transparent expert provenance.** Most free resources give scam *tips*; few give an expert-signed, source-cited, divergence-aware module with official reporting links per region.
5. **Accessibility as a hard CI gate** (axe/pa11y + manual AT matrix + senior-usability checklist + readability gate) — competitors assert accessibility; few enforce it in CI, and none publish the matrix.
6. **Offline-first for poor-wifi senior centres** — a real delivery constraint most web-portal competitors ignore.

---

## 4. Differentiators to win

1. **Truly open, forkable, jurisdiction-portable.** CC-BY content + MIT code + region-keyed reporting/scam data = the only "take it, translate it, brand it, host it offline, teach it tomorrow" option. This is the moat: AARP/GCF/Age UK *can't* be forked; we can.
2. **Expert-gated, source-cited, "not advice" safety modules** — transparency competitors don't publish (PR-tied review log with named credential/scope/date).
3. **Accessibility + senior-usability as enforced CI gates**, with a published AT matrix and readability gate — verifiable, not asserted.
4. **Currency-by-design** (durable concepts, abstracted diagrams, dated vendor links, CI link-checks, visible "last checked" stamps) vs. competitors' silent UI rot.
5. **Zero-PII, product-neutral, no-ads** — defensible duty of care toward a fraud-targeted population; no vendor steers learners into an ecosystem.
6. **Single-source multi-format** (web + offline PWA + print + large-print + easy-read + slides) — meets learners and facilitators where they are, including on paper.

---

## 5. Claude API leverage (and hard limits)

**Where Claude adds the most value (all human-verified before ship):**

1. **Plain-language drafting + reading-level enforcement.** Draft and *down-level* lessons to the Grade-6 target, generate glossary entries, produce the easy-read variant, and pre-flag jargon — Claude as a tireless first-pass plain-language editor feeding the human readability gate. (Claude drafts; the CI metric + human plain-language reviewer decide.)
2. **Scam-example fixture generation from authoritative sources.** Given an FTC/IC3/CISA source, draft *original, clearly-labelled fictional* phishing/smishing fixtures (fake names/numbers, "EXAMPLE" watermark) and the red-flag breakdown — avoiding reproduction of real brand assets. Big time-saver for the most labour-intensive content.
3. **Currency / staleness triage.** Periodically diff a unit's prose against the current vendor "official steps" page (via fetch) and against current FTC/IC3 scam advisories, and *flag* units whose UI references or scam taxonomy look stale, drafting a proposed update for human + expert review. This directly attacks the §1(A)/§1(B) currency weakness.
4. **Source-divergence summarisation + citation hygiene.** Summarise where official sources differ on a safety action, draft the "we link both" treatment, and check that every claim has a live, dated citation.
5. **Translation drafting + back-translation safety-check** (draft only; human safety-reviewer mandatory for high modules).
6. **Accessibility + readability lint assistance** in CI (e.g., flag long sentences, undefined terms, missing alt text) as advisory signals.

**Where Claude must NOT decide (hard human/expert gates — wire these as guardrails, not preferences):**

- **Accuracy & currency of any UI step or factual claim is human-verified.** No shipping a step Claude "believes" is current — UI guidance must be verified against the live vendor page by a human; **no fabricated steps, menu names, or settings paths.**
- **Scam/fraud, money, and health-gov guidance is credentialed-expert-signed-off and source-grounded (FTC/IC3/CISA/CFPB/Medicare etc.).** Claude may draft; only the named expert approves. No Claude-invented reporting numbers, agencies, or "what to do if scammed" steps.
- **Reporting links and scam-pattern data are human-verified live** — never an LLM-hallucinated URL or hotline.
- **Accessible pedagogy is reviewed by an a11y/older-adult-education human** — Claude does not certify WCAG conformance or pedagogy suitability.
- **No exploitable-behaviour instructions, ever** — the non-goal guardrail (remote access, code read-out, gift cards, calling numbers from messages) is reviewed by human + expert against Claude output specifically, since an LLM could "helpfully" generate exactly the wrong instruction.
- **No real-credential practice flows, no PII collection** — Claude-generated activities are audited for this.

(Practical: a `claude-assisted: true` provenance flag on any unit Claude touched, so reviewers know to scrutinise it; Claude output never auto-merges; high-module Claude drafts carry an extra "expert must verify" checklist.)

---

## 6. Ten concrete optimizations

1. **Add a per-unit currency model:** `uiSurfaces[]`, `vendorStepsUrl` (CI link-checked), per-unit `reviewByDate`/`staleAfter`, and a learner-visible **"guidance last checked: <date>"** stamp. Fail the build on broken `reportingLinks`/`vendorStepsUrl`.
2. **Introduce a `scamPatterns` data layer** (tactic → red-flags → official source → verifiedDate), reviewable independently of lesson prose, so new scams (AI-voice grandparent, crypto/investment, toll/text smishing) can be added without re-reviewing the whole module, and current FTC/IC3 figures can be refreshed.
3. **ADR for UI depiction:** original **abstracted/redrawn UI diagrams** (not literal screenshots) — solves copyright + currency + the lost-visual-scaffolding problem for low-confidence learners simultaneously.
4. **Pre-write a bounded expert-review rubric/checklist** so credentialed sign-off is a ~2-hour task, and target *institutional* expert pipelines (AARP Fraud Watch, state APS, ACFE, AFCPE) to de-risk the project's true critical path.
5. **Add learning-science pedagogy patterns** to the senior-usability layer: "you can't break it" framing, errorless practice, undo/escape modelling, spaced repetition, no time-limited or precision-dependent interactions (codify the last as a checklist item, backed by WCAG 2.2 target-size/dragging criteria).
6. **Pair the automated readability metric with a human plain-language + glossary-coverage check** and a shared `terms` data layer giving safety terms one expert-approved canonical definition reused across modules.
7. **Treat the scam-recognition pre/post quiz as high-risk content** (expert-gated) — a wrong answer mis-teaches a fraud-targeted learner.
8. **Run the a11y gate on print/large-print outputs too** (reflow, paper contrast, font embedding), since paper artefacts are first-class.
9. **Make staleness self-service:** auto-flag units past `reviewByDate`, and structure content so a *non-expert volunteer* can refresh a vendor link or scam pattern without reopening the whole module — directly addressing the maintenance/bus-factor risk.
10. **Ship a Claude-assisted "currency triage" maintenance job** (fetch vendor/FTC pages, diff, flag, draft updates for human+expert review) and tag any Claude-touched unit with a `claude-assisted` provenance flag.

---

## 7. Parallel & perpendicular spin-offs

**Reusable engine (the highest-leverage extraction):** a **"how-to-guide engine with currency-tracking"** — the content schema + multi-format build (web/print/large-print/slides) + readability gate + citation/provenance lint + **the currency layer (`uiSurfaces`, dated vendor links, CI link-check, staleness flags) + jurisdiction-keyed data layer**. This is a generic *accessible, openly-licensed, expert-gated, currency-tracked civic how-to platform* — not senior-specific. Most Hee-Lee Oss public-good content projects need exactly this.

**Direct ties to sibling projects:**
- **media-literacy-curriculum** — shares scam/disinformation overlap (impersonation, fake-news, deepfakes), the same readability/a11y/citation gates, and the same expert-gate pattern; scam fixtures and "spot the red flag" pedagogy transfer.
- **know-your-rights** — same high-risk "not advice" + jurisdiction-keyed-data + expert-sign-off architecture; reporting-links layer generalises to legal-aid/rights channels per region.
- **benefits-navigator** — same "orientation not advice," jurisdiction-portable official-links, plain-language, and currency-tracking needs (benefit portals change constantly); strong content adjacency (Medicare/health-gov module already overlaps).
- **fact-check-toolkit** — shares the source-divergence-precedence engine, citation/provenance lint, and the Claude-assisted currency-triage job (verify-against-authoritative-source pattern).

**MCP server opportunity:** an **"authoritative-source currency & citation" MCP server** exposing tools like `check_link_freshness`, `fetch_official_steps(vendor, surface)`, `latest_scam_advisories(jurisdiction)`, `verify_reporting_channel(region)` — used by the maintenance/triage agent across *all* of the above projects to keep how-to guidance current and citations live. This is the natural shared infrastructure that makes "currency-by-design" cheap to operate, and the clearest cross-project Claude leverage point.

**Perpendicular:** a **facilitator-training mini-track** (teach the volunteer how to teach), and a **caregiver-tailored variant** (already in the backlog) — both reuse the same corpus with a different framing layer.

---

## 8. Open questions

1. **Is DigitalLearn (or any competitor) actually relicensable?** Confirm DigitalLearn's reuse terms — if it's CC-licensed, partnering/remixing beats rebuilding; if not, the open-license differentiator is even stronger. (Could not confirm an open license in research; treat as "free to use, not confirmed free to fork.")
2. **Screenshots vs. abstracted diagrams** — needs an ADR; affects copyright exposure, currency, *and* learner comprehension. Highest-impact unresolved content decision.
3. **Which jurisdiction first, and is "portable from day one" worth the added schema cost** vs. US-first then generalise? The data-layer design implies portability is cheap — validate that assumption early.
4. **Expert pipeline** — can institutional partners (AARP Fraud Watch, APS, ACFE, AFCPE, health-literacy orgs) supply reviewers, given the project's entire high-risk value is blocked on them?
5. **Long-term institutional owner** — given the decay-prone corpus and TBD maintainer/steward, should the eventual home be a library association / Age-UK-type body rather than a lone maintainer?
6. **Should the project partner with, rather than compete against, Cyber-Seniors / EveryoneOn / libraries** — they solve *delivery* and *access*; this project solves *open accessible content*. The complementary fit suggests distribution partnerships over competition.
7. **Currency SLA** — what is the committed re-verify cadence for (a) reporting links, (b) scam patterns, (c) UI steps, and who is accountable when the maintainer is volunteer/TBD?
8. **Legal review** of the paraphrase/citation/fixture/abstracted-diagram stance (agency seals, brand depiction) — already flagged; needed before high modules ship.
