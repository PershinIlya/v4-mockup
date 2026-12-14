---
status: draft
owner: the product owner
last-reviewed: 2026-12-14
---

# Handoff: V4 mockup session (27 to 30 October 2026)

Summary of one long Claude Code session that built this repository, for work that continues in
the Claude project "V4" without that session's context. Read `CLAUDE.md` and `README.md` first;
this file only adds the history, the reasons and the open ends.

## 1. Goal

A disposable mockup of V4, the rebuild of a clinical EEG and ERP decision support platform (V3 is
the legacy system), to show the clinical lead and the CTO what the specification means in
practice. Nothing here is product code (V4 is built under a quality management system).

Deliverables of the original task:

1. **Template coverage:** the 16 legacy (V3) Word templates the product owner uploaded, modelled
   in the I6 block schema (device, clinic and clinician blocks), pseudonymised. Question: does the
   schema cover about 90 %? Answer at the time: about 83 % of elements for English and German
   templates (93 % with three schema gaps closed), Japanese about 60 %; 46 % of clinic texts use
   claim wording. See `docs/template-coverage.md`.
2. **Sample report:** one synthetic child (eyes open, eyes closed, VCPT; with an earlier
   measurement) as PDF in three clinic styles (Japanese, German, English), text only from fixed
   sentences.
3. **Clickable prototype** of the clinician's workflow, published as a private Claude artifact.

Later requests of the product owner widened 3 into a product-like web app (not a spec
checklist), in the company's design heritage (navy and lime, README M27), with a full German
interface, more patients, plausible electrophysiology, and repeated revisions against the
specification as it moved.

## 2. State at handoff

- **Branch:** `claude/mockup-build` (pushed; 43 commits; `main` has only the first two). Last
  commit `741b656` "Update the mockup to the specification of 30 October", independently reviewed
  with no blocking defect left. No pull request was opened (none was asked for).
- **Published prototype:** private artifact https://claude.ai/artifact/S42FmeXQhwwrUeBbPoXcUf,
  version 11 (= `741b656`). A second artifact, https://claude.ai/artifact/RVp9BoQKmY4f5z93FpoViE,
  was a work-in-progress preview and is obsolete.
- **Files sent to the product owner for the meeting:** the built prototype as one HTML file
  (`outputs/prototype/v4-clinic-workspace.html`, about 4.6 MB, git-ignored, rebuild with the
  commands below) and the PDFs in `outputs/sample/`.
- **Specification the mockup matches:** the shared document as read on 30 October at 14:27 UTC,
  and `PershinIlya/v4` at commit `7ca8a5b` on branch `claude/ecstatic-ramanujan-05u17i`. Both
  have very likely moved since: re-diff before any further work (section 7).

## 3. Decisions made in the session and why

None of these is a specification decision; each is a mockup choice listed in README (M1 to M122).

- **Synthetic data only, hard rule 1.** One child, MOCK-042 (girl, 10 years), three
  measurements (M0 23 Sep 2025, M1 12 Mar 2026, M2 15 Sep 2026); MOCK-057 (one condition below
  the minimum analysed time) and MOCK-061 (adult outside the norm age range). Norms are invented
  ("Mock norms"). The child has four stable deviations chosen so that together they match no
  published pattern of any condition (hard rule 5; an earlier profile read as the target
  condition and was replaced). `mockup/synth.py` runs 169 acceptance checks for plausibility.
- **Marking follows correction for multiple comparisons, never |z| >= 2.** First a stand-in
  (Benjamini-Hochberg per block), now the false discovery rate method chosen in 3.2 of 30
  October. Sentences, badges and counts follow the boolean `marked`; colours stay continuous.
- **One text library for both pipelines** (`mockup/textlib.py`), one rounding rule, one
  forbidden-word list (`mockup/checks/terms.py`), with checks that PDF and prototype agree.
- **Real templates never enter the repository (hard rule 2).** Only pseudonymised structural
  models in `coverage/models/`; legacy placeholder names were replaced by neutral labels after a
  6-word n-gram check. The raw templates lived only in the session's scratchpad, which is gone.
- **Clinic C is a pseudonym; logos are placeholders; no company name or logo in the artifact.**
- **Workflow rules shown in the prototype:** issuing needs confirmed segments, cleaning,
  frequency markers, ERP peaks and the ERP peak review; after issue the steps are read only and a
  correction makes v2 "replacing v1, reason"; a rejected recording gives no results; read-only
  roles (assistant, company support) cannot change anything; clinic users cannot edit templates
  in release 1 (they request a change).
- **Cleaning in legacy terms** (proposed ADR 0003): ICA component maps matched against six
  reference maps at |r| >= 0.9, 18 components after average reference.
- **ERP peak review replaces the channel ERP checklist** (table 3.3 and I8 of 30 October): the
  system pre-fills deviations where a peak is clear; the clinician confirms.
- **MOCK-061 (outside the norm age range):** values only, no report can be issued; block versus
  allow-with-mark is shown as open for the clinical lead.
- **Reaction time figures as in V3** (over trials and histogram, audit 14b) were added at the
  product owner's request as a display of the core VCPT results; their status is left to the
  clinical lead (README M117 to M122).
- **Removed at the product owner's request:** prototype v1; the "V3 template mapping" page (too
  complex, no clear purpose). The template coverage document stays.
- **Pace:** the product owner twice asked to slow down and once cancelled two side agents
  (a German and Japanese language review and a meeting guide) as not needed at the time.

## 4. Work done, by area (see `git log` on the branch for detail)

- **Template coverage:** `docs/template-coverage.md`, `outputs/template-coverage.pdf`,
  `coverage/models/T01.json` to `T16.json`, `mockup/coverage_summary.py`.
- **Synthetic data:** `mockup/synth.py`, `data/synthetic/case_mock042.json`, `case_mock057.json`,
  `case_mock061.json`.
- **Report pipeline:** `mockup/textlib.py` (EN, DE, JA), `render.py`, `figures.py`, `i18n.py`,
  `layouts/`, `pdf.js`, `clinic_templates/` (CT-A Japanese, CT-B German, CT-STD and CT-C English;
  versioned device block references with variants). Output in `outputs/sample/`: three clinic
  PDFs plus an issued v1 and a v2 correction of Clinic C (8 to 10 MB each, vector figures).
- **Prototype:** `mockup/prototype2/` (`shell.html`, `modules/a_workspace.js` to `g_sources.js`,
  `build_data.py`, `build.py`, `smoke.js`, `CONTRACT.md` for data and APP API). Covers worklist,
  patients, upload (incl. earlier recording and upload errors), EEG viewer, cleaning, results
  (spectra, maps, ratios, asymmetry, coherence incl. lagged and four global types, sLORETA region
  values, alpha reactivity, ERPs and peaks, VCPT incl. RT figures, frequency markers, ERP peak
  review), compare, report editor, issue, correction, templates, roles, audit log, settings
  (consent, deletion, hosting, export), empty clinic, English and German.
- **Checks:** `mockup/checks/` (text, terms, rounding parity, template parity, page text, sample
  PDFs, report ids).
- **Docs:** `README.md` (contents and assumptions M1 to M122), `docs/spec-digest.md` (+ PDF),
  `docs/review-2026-10-29.md` and `docs/review-2026-10-29-evening.md` (review fix lists).

Rebuild everything:

```
python3 -m mockup.synth && python3 -m mockup.textlib
python3 -m mockup.prototype2.build_data && python3 -m mockup.prototype2.build
python3 -m mockup.render mockup/clinic_templates/clinic_c_en.json outputs/sample/report_clinic_c_en.pdf
python3 -m mockup.checks.text_check && python3 -m mockup.checks.rounding_parity
node mockup/prototype2/smoke.js
```

## 5. Open questions (for the product owner, the clinical lead or the CTO)

- **"Core, proposed" placement:** 3.2 "Settling the core" (30 October) builds the six proposed
  analyses as separate modules, decided after Q1; the mockup shows them inside the core
  workspace. Say so at the meeting, or move them.
- **MOCK-061:** block the report outside the norm age range, or allow it with a mark.
- **Reaction time figures:** core or not (clinical lead, README M91).
- **German and Japanese texts are not reviewed** by a qualified bilingual clinician (M10, M32).
- **Spec repository lag:** on 30 October the repository (G10) still called the frontal theta /
  parietal alpha ratio a later module while the shared document had it as Core, proposed.

## 6. Known defects and loose ends (not blocking)

- Synthetic data: beta coherence slightly raised over the whole scalp beyond the 7 stable pairs;
  eyes closed posterior total power does not dominate frontal power although alpha does; NoGo N2
  not larger than Go N2.
- "Reject recording" is offered during a correction of an issued report with misleading text.
- Last review's should-fix items: the annotated Clinic C PDF splits the source regions block
  (page 11); a few stale status texts (open reason strings in `build_data.py`, "Outside the core"
  notes in `b_results.js`, digest row 3, `docs/template-coverage.md` line 32).
- The artifact viewer blocks downloads (activity log CSV); the HTML file works.
- PDFs are large (vector ERP grids); rasterising figures would shrink them.
- Not started: a meeting guide (walkthrough for the clinical lead and the CTO).

## 7. Next steps

1. Re-read the shared document and `PershinIlya/v4` (latest branch) and list what changed since
   30 October 14:27 UTC against README assumptions and the prototype; fix contradictions first.
2. Decide the open questions above with the product owner; update README assumptions.
3. If the meeting still lies ahead: a short meeting guide, then rebuild, review against the
   specification and hard rules 1, 2 and 5, publish to the same artifact URL.
4. Follow the current agent limits in `PershinIlya/v4` `CLAUDE.md` (at most 4 agents in total,
   no Workflow tool) and in this repository's `CLAUDE.md`.

## 8. Where materials live

- **This repository:** `PershinIlya/v4-mockup`, branch `claude/mockup-build`.
- **Specification repository:** `PershinIlya/v4` (read only from here); legacy audit in
  `docs/10-legacy/inbox/rg-rebuild-kb/`, requirements in `docs/20-requirements/`, open questions
  in `docs/40-research/open-questions.md`.
- **Shared document:** Google Doc "V4: key specification and open questions", id
  `10kjody6kNlUM6S5Ik_KOca2U3gf88XdDiCA4rzbRsiM` (read only, never edit).
- **Legacy templates:** uploaded by the product owner as a zip in the session of 27 October;
  never committed, and the session copy no longer exists. Ask the product owner if they are
  needed again.
- **Notion:** not used by this session. Confidential business context is in the product owner's
  Notion page referenced by earlier versions of `PershinIlya/v4` `CLAUDE.md`; keep it out of
  this repository.
- **Artifacts:** see section 2.
