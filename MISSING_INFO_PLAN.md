# Missing-Information Plan — Paper 5 (Organization-as-CAS Characterization)

```
Document:   MISSING_INFO_PLAN — paper 5 gap register
Purpose:    Every piece of information the draft (main.tex) needs but does not
            have, tied to the phase of oha-simulation-v2/docs/FORWARD_PLAN.md
            that produces it, with the action that closes it.
Created:    2026-06-11
Traces to:  main.tex (this folder), practicum proposal §sec:methodology (OHRA
            construction, Step 3, RQ2.2–2.4, refinement map, Phase-3 protocol),
            oha-simulation-v2 docs/FORWARD_PLAN.md (esp. Phase 8; Revision-1
            items 1, 4, 8), docs/specs/SRS.md (CON-008/009, SR-ANA-009/010,
            SR-INS-002, OQ-INS-3, OQ-DYN-3), docs/design/sdd/SDD-DYN.md
            (DD-DYN-001/002), oha-simulation/docs/THREATS_TO_VALIDITY.md (T3,
            defensible reframe), 04-family-as-cas-calibration/MISSING_INFO_PLAN.md
            (G2/G7 precedents), docs/experiments/citation_verification.md
            (org set = empty)
Status:     Active. Close gaps by editing this file with evidence pointers.
```

Draft conventions: `main.tex` flags every gap-dependent statement with
**[LEAD — verify before citing: …]** (G5/G12-class) or **[PENDING — …]**
(phase-output-class). A gap is closed when its flags can be removed with an
evidence pointer.

---

## Gap register

### G1 — OHRA v1.0 does not exist; OHA item set not versioned  *(blocks §3, every agreement analysis)*

- **What's missing:** (a) OHRA v1.0 itself — the four-step construction
  (construct extraction from public OHI/DOCS descriptions, referent-shifted
  drafting, the overlap-control pass against the OHA pool, advisor/committee
  expert review) and the pre-characterization freeze; (b) the OHA item pool
  imported into the v2 system as a versioned instrument definition with
  provenance (which pool version, source document, edits) — the D-1
  import-with-provenance precedent applies; (c) reconciliation of the SDD-INS
  note ("parts of OHRA are copyrighted") with the construction procedure
  (project-authored, referent-shifted): record that the *sources* are
  proprietary, the OHRA items are not, with SR-INS-004 hash-only storage as the
  safety valve for any exemplar-derived phrasing.
- **Forward-plan anchor:** Phase 8 step 1 (CSCI-INS OHA/OHRA definitions);
  proposal OHRA construction procedure + freeze point; SR-INS-002.
- **When:** **start now** — instrument authoring and expert review are
  documents-and-committee work with **no dependency on Phases 4–7** (the
  proposal commits OHRA construction to Summer 2026 in parallel with Rung-1
  calibration; only the characterization *runs* are phase-gated — see G10).
- **Done when:** OHRA v1.0 frozen with construction log + review record;
  OHA pool imported with provenance; correspondence map recorded (G-linked to
  §3.3); licensing note reconciled.

### G2 — Rung-3 control suite absent from FORWARD_PLAN Phase 8  *(blocks §5.3, §6.1)*

- **What's missing:** Phase 8 steps 1–5 contain no floors, no noise-floor
  re-measure, no persona-only null, and no channel activity gate — the same
  hole paper 4's G2 found in Phase 7. Required amendment (mirrors the Phase-7
  amendment pattern and Phase 2 step 4 / Phase 3 step 3):
  - new step 0a: re-measure C0 noise floor per instrument (OHA, OHRA, genre
    comparator) at Rung-3 serving concurrency; register as named baselines
    (Revision-1 item 1: the floor is a backend × concurrency property);
  - new step 0b: C1 **genre-prior floors** per architecture — naive
    administration of OHA/OHRA/genre-comparator; meaning shifts at this rung
    from recall measurement to genre-prior structure measurement; measured
    per instrument (Revision-1 item 4: naive policy is instrument-asymmetric);
  - new step 0c: C2 persona-only null arm budgeted into every characterization
    cell matrix;
  - new step 3a: binding org-channel activity gate G (class separation over
    the C0 floor through the biography channel + org encoding-fidelity margin),
    pass required before any characterization read.
- **Forward-plan anchor:** Phase 8 steps; SR-VAL-001/002/009/010 analogs;
  SR-EXP-007.
- **When:** spec edit now (Phase-0-style docs work, PI approval); runs execute
  inside Phase 8.
- **Done when:** FORWARD_PLAN Phase 8 amended (PI-approved) and PR-9b carries
  the control thresholds.

### G3 — PR-9a/PR-9b not yet written  *(blocks §5.1; Appendix A is the skeleton)*

- **What's missing:** the two registrations themselves. PR-9a: org system spec
  (state vector + class map, role→perception rule forms with sourcing labels,
  frozen-vs-configured boundary, event vocabulary + posited magnitudes, context
  factor levels, texture-validator extension). PR-9b: characterization matrix +
  thresholds (incl. the proposal-planned domain-level convergent floor r ≥ .40
  as comparator-usability, not OHA success), control thresholds, genre-comparator
  role, pilot-commensurability spec, length-matched control, refinement decision
  rules + iteration bound, power/N from measured variance inputs, verdict
  templates, disclosures. **Phase 8 is currently the only run-bearing phase
  with no pre-registration point — anti-HARKing exposure is highest exactly
  where there is no ground-truth gate.**
- **Forward-plan anchor:** §2 pre-registration infrastructure;
  PreregistrationGuard; D-7 ordinal-only precedent (Revision-1 item 8).
- **When:** rule *forms*, interpretation table, and verdict templates draftable
  now from main.tex Appendix A; power section needs G2 step-0a floors and
  Phase-4 cost constants; commit both before any Rung-3 cell inspection.
- **Done when:** both files committed to
  `oha-simulation-v2/docs/experiments/preregistrations/` with hashes predating
  any Rung-3 cell inspection.

### G4 — Org ground-truth state vector, archetypes, classes, events  *(blocks final §4.2, §4.4, §4.5 wording)*

- **What's missing:** v2 spec-level commitments: the organizational
  `GroundTruthState` variable set (draft §4.2 carries a working proposal:
  strategic alignment, workload/pressure load, resource adequacy, process
  capability, leadership stability, communication quality, psychological-safety
  climate, adaptation capacity — **subject to the non-isomorphism rule: the
  state vector must not be the six OHA domains restated**, or comparative
  fidelity becomes a tautology); the class map (healthy/strained/declining/
  crisis) with ordinal-only bands (D-7 precedent); org role-persona archetypes;
  the event vocabulary (leadership change, reorg, resource reduction, incident)
  with design-posited, labeled magnitudes + the magnitude-sensitivity sweep;
  trajectory family definitions (improving, declining, crisis-and-recovery,
  stable-under-pressure); and the SR-RCC-014 analog for organizational
  frequency/intensity texture + validator list extension.
- **Forward-plan anchor:** Phase 8 step 2; SR-RCC-002/013/014 analogs;
  SDD-DYN CSC-DYN-EVT/TRJ; OQ-DYN-3 (3-role default stands).
- **When:** spec edits now (docs only); independent of GPU work.
- **Done when:** SRS/SDD-RCC/SDD-DYN amended with the org analogs and RTM rows;
  PR-9a cites the committed spec.

### G5 — Org role→perception rules (no Rung-2 analog)  *(blocks §4.3)*

- **What's missing:** the rule content for frontline/supervisor/executive
  perception of unit state. **These parameters have no family-rung counterpart
  and arrive uncalibrated** — DD-DYN-001's freeze covers what Rung 2
  calibrated; family roles are not org roles. Each rule form must be
  literature-sourced (verified) or explicitly design-posited, pre-registered in
  PR-9a, frozen at commit, with the perception-off null (C3) and role-sensitivity
  sweep (C4) run at Rung 3 in every cell and divergence reported only decomposed
  (SR-ANA-010 carried up).
- **Leads (UNVERIFIED — verify against primary sources; do not cite from this
  list):** self–other rating agreement reviews (Fleenor et al.; Atwater &
  Yammarino tradition); leader–member perceptual distance studies;
  360-degree-feedback rating-discrepancy literature; hierarchical-position
  effects on climate perception.
- **Forward-plan anchor:** CSC-RCC-SYS PerceptionDeriver (org instantiation);
  PR-6 precedent (family rules); SR-VAL-007.
- **When:** literature verification can start now; lands in
  citation_verification.md (org set, with G12).
- **Done when:** PR-9a rule table committed with per-rule sourcing labels;
  §4.3 \lead{} flags cleared or rules re-labeled design-posited.

### G6 — Psychological-safety operationalization  *(blocks §4.6, robustness analyses)*

- **What's missing:** the committed dual entry — psychological-safety climate
  as a state variable (reaching the engine only via biography texture) and
  administration condition as context factor levels (e.g., anonymous-external
  vs. identified-leadership-sponsored), per SR-RCC-012; plus the pre-registered
  **predicted-threatening-item hypotheses** (which OHA items distort under low
  safety — the org analog of the clinical rung's PR-4 selective-distortion
  structure), drafted from the psych-safety / socially-desirable-responding
  literature.
- **Leads:** edmondson1999, frazier2017, paulhus1984, viswesvaran1999 are in
  the vetted bib; **claim-fit for this specific use is unverified** (G12).
- **Forward-plan anchor:** SR-ANA-009 (distortion robustness under low
  psychological safety); SR-RCC-012; PR-4 precedent.
- **When:** draftable now; hypotheses commit in PR-9b.
- **Done when:** PR-9a context factor levels + PR-9b item hypotheses committed.

### G7 — Pilot-commensurability spec for the predicted profile  *(blocks §5.2, §6.4)*

- **What's missing:** the committed specification binding the predicted
  measurement profile to the Phase-3 pilot's statistical world: unit
  configurations (3–5 units × 5–10 respondents), role mixes and the ≥3-per-role
  / ≥3-assessors-spanning-≥2-roles suppression rules, the estimators
  (role-stratified means; r_wg(j)-family agreement per james1984/lebreton2008),
  small-sample uncertainty at pilot N (not seed variance only), and the
  directional comparison rule per bridge-table row. **Without this the RQ3.1
  bridge fails by construction** — a large-cohort population-estimator profile
  is incommensurable with anything the pilot can produce.
- **Forward-plan anchor:** proposal Phase-3 administration/aggregation protocol;
  RQ3.1 (directional consistency); SR-ANA-006.
- **When:** draftable **now** from the proposal's protocol section; finalized in
  PR-9b.
- **Done when:** PR-9b §4 committed; §6.4 bridge-table shell columns fixed.

### G8 — Genre-comparator role decision + wording provenance  *(blocks §3.5, genre-floor design)*

- **What's missing:** (a) the decision on the licensing-safe Q12-style
  comparator's analytic role: genre anchor for C1 floors (draft's designed
  role), optional discriminant comparator, or exclusion; (b) the OQ-INS-3
  wording-provenance check (paraphrased, licensing-safe scaffold — confirm no
  proprietary item is reproduced).
- **Forward-plan anchor:** SR-INS-002; OQ-INS-3 (SDD-INS §7); Phase 8 step 1.
- **When:** decision now (it shapes G2's step-0b floor design); provenance
  check before any use.
- **Done when:** PR-9b §3 names the role (or exclusion); provenance note
  recorded in SDD-INS/instrument definition.

### G9 — Rung-1/Rung-2 inheritances  *(blocks §2.1/§4.1 placeholders, §5.7 constants, all of §6)*

- **What's missing:** the selected architecture (Phase 4 bake-off, PR-3), frozen
  process weights + temperature (Phase 5, PR-4/PR-5), Rung-1 register verdicts
  (Phase 6), the frozen Rung-2 relational machinery + its bounded uncertainty
  statement incl. any documented shortfalls (Phase 7, PR-6a/b), **and the
  E4/D-3 obscure-instrument transfer outcome that caps this paper's §7/§8
  transfer language** (currently: speculation ceiling).
- **Forward-plan anchor:** Phases 4–7 outputs; DD-DYN-001/SR-DYN-005;
  Phase 7 step 6 (D-3); CON-008.
- **When:** automatic as the program executes; paper-side task is keeping the
  \pending{} placeholders honest and the Discussion inside the T3 cap.
- **Done when:** \pending{Phase 4/5/7} flags replaced with frozen values + run
  IDs; T3/E4 register entry quoted in §7.

### G10 — Timeline reconciliation (proposal vs. forward plan)  *(committee-facing; blocks no section)*

- **What's missing:** the Rung-3 extension of the decision paper 4 logged as
  G7: proposal commits Step 3 (OHA characterization) to Fall 2026; FORWARD_PLAN
  sequences Phase 8 strictly after the Phase-7 (Rung-2) freeze, which follows
  GPU-bound Phases 3–6 (Phase 3 in build as of 2026-06-10).
- **Options:** (a) parallel-build/sequential-runs — everything in G1–G8 that is
  authoring/spec/registration work proceeds on the proposal's calendar
  (notably **OHRA v1.0 construction + freeze in Summer 2026, which has no
  phase dependency** — Phase 8 step 1 conflates instrument authoring with
  definition loading); binding characterization runs wait for the Rung-2
  freeze; committee communications report Step-3 *readiness* vs. *execution*;
  (b) revise proposal language to match plan sequencing.
  Recommendation: (a), jointly with paper 4's G7 decision — one wording change
  in committee communications covers both rungs.
- **When:** decide before the next committee-facing status report.

### G11 — Refinement-iteration protocol + OHA v1.0 freeze procedure  *(blocks §5.5)*

- **What's missing:** the committed bound on refine-and-re-run cycles (draft
  proposes ≤ 2 within the characterization budget), the change-log format
  (item × diagnostic × rationale × action), the dual-justification rule
  (diagnostic + human-evaluable construct/wording rationale; metric-only
  insufficient — the anti-simulator-overfitting mitigation), advisor/committee
  review before freeze, the **final frozen-pair characterization run** rule
  (only its numbers are reported / bridged), and the v1.1 discipline for
  post-freeze findings.
- **Forward-plan anchor:** SR-ANA-009 action vocabulary (RefinementPlanner);
  proposal tab:refinement-map + sec:oha-refinement boundaries; Phase 8 steps
  3–4.
- **When:** protocol draftable now; commits in PR-9b §6.
- **Done when:** PR-9b §6 committed; §5.5 \pending{} flag cleared.

### G12 — Citation org-set verification  *(blocks clearing §1–§5 \lead{} flags)*

- **What's missing:** the **org set** in
  `oha-simulation-v2/docs/experiments/citation_verification.md` (same table
  format as the GAD-7 set), covering: (a) claim-fit of already-vetted bib
  entries for their specific uses here — camp2024 (OHI nine outcomes /
  proprietary system), denison1990/denison1995 (DOCS traits + validation
  status), chan1998 (referent-shift composition), james1984/lebreton2008
  (r_wg(j) usage), edmondson1999/frazier2017/paulhus1984/viswesvaran1999
  (distortion-prediction sourcing, with G6); (b) new leads not in the vetted
  bib — Q12/engagement meta-analytic literature (Harter et al.) as genre
  anchor, corpus-presence reasoning for the engagement/climate genre, and the
  G5 perception-gap leads. New sources enter references.bib **only after**
  verification; until then they exist solely as \lead{} flags.
- **Forward-plan anchor:** §5 citation rule; citation_verification.md format.
- **When:** **start now** — pure literature work, no GPU, no phase dependency.
- **Done when:** org set exists; every \lead{} in main.tex cleared, re-labeled
  design-posited, or the dependent claim dropped.

---

## Sequencing summary (what can start today, in order of leverage)

1. **G1** OHRA construction + OHA pool import → the paper's §3 and the entire
   agreement analysis depend on it; no phase dependency; longest authoring lead.
2. **G12 + G5** citation org-set verification (incl. perception-gap leads) →
   unblocks PR-9a sourcing labels and §1–§5 \lead{} flags.
3. **G2 + G4** spec amendments to FORWARD_PLAN Phase 8 / SRS / SDDs (docs only).
4. **G7 + G6 + G11** pilot-commensurability, psych-safety, and refinement-protocol
   drafting from the proposal → feed PR-9b.
5. **G3** PR-9a/PR-9b assembly from Appendix A once 2–4 land; commit before any
   Rung-3 cell inspection.
6. **G8 + G10** decisions (genre-comparator role; timeline) before the next
   committee communication.
7. G9 closes automatically as Phases 4–7 execute.

## What the draft may NOT do while gaps are open

- State any OHA/OHRA characterization value, agreement level, or robustness
  result as existing (G9 + Phase 8; everything in §6 stays \pending{}).
- Present OHA–OHRA agreement *levels* as informative even when they exist —
  the levels-uninformative commitment (§3.3) is structural, not gap-dependent.
- Cite any G5/G12 lead as a source, or let a \lead{} flag survive into a
  submitted version.
- Declare the genre comparator's role before the G8 decision is recorded.
- Use the words "valid," "validity," or "validation" of any Rung-3 output
  except inside an explicit negation (CON-009; ScopeGuard will flag it anyway).
- Promise transfer language beyond the register's current speculation cap
  (G9 / E4-D-3).
