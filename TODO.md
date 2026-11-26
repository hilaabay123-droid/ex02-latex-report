# TODO: ClosetTwin Business Plan

Status: ☐ open · ◐ in progress · ☑ done · ⧗ blocked. Each task has **one** owner and a **check** that proves it is done.
Stages and dependencies are in `PLAN.md`.

## Release status

| Task ID | Status | Evidence |
|---|---|---|
| T2.1, T2.3–T2.4 | ☑ Template checks passed | [Skeleton test image](docs/screenshots/cls-stage-1.png), [QA font check](qa/reports/06-final-qa-super.md), [contents image](docs/screenshots/shot-contents.png), and [component demo](docs/screenshots/cls-components-150dpi.png). |
| T2.2, T2.6 | ☐ Implemented, specific demos unverified | QA passed the [report's Hebrew page](qa/reports/06-final-qa-super.md). The [cover](docs/screenshots/cls-stage-5.png) and [banner with footer](docs/screenshots/cls-stage-2.png) are visible in separate renders. The chapter 14 check page and three-page cover demo remain unverified. |
| T2.7, T4.1–T4.2 | ☑ Build checks passed | The [command reference](docs/cls-commands.md) documents the IEEE bibliography. [Release QA, REL1–REL2](qa/reports/07-release-check.md) records a clean four-command build of [the full example](main.tex), with ten chapters and the [Hebrew summary](chapters/00-summary-he.tex). |
| T6.1–T6.8 | ☐ In the PDF, checklist unverified | [Figures](figures/) and [Chapter 1 stat cards](chapters/01-intro.tex) appear in the [report](main.pdf). [QA](qa/reports/06-final-qa-super.md) records visual checks, including F5 and F6. Full [§8 checklist](art/chart-style-guide.md) coverage remains unverified. F6 shows retailer economics under [PRD decision MC-2](PRD.md), which supersedes the break-even month specification in T6.6. |
| T7.1–T7.11 | ☐ Written and compiled, additional checks open | [All chapter sources](chapters/) are in the [successful release build](qa/reports/07-release-check.md). [Final QA](qa/reports/06-final-qa-super.md) verifies the Hebrew layout and records the five-page Chapter 8, accepted in [PLAN decision D-4](PLAN.md). Full chapter-by-chapter verification of page budgets, claim attribution, and forbidden commands remains open. |
| T10.1–T10.2 | ☑ README and reproducibility verified | The [README](README.md) has the four build commands, links to the [MiKTeX package list](docs/template-README.md) and skill files, and shows the repository structure. [Release QA, REL1 and REL5](qa/reports/07-release-check.md) records the 46-page fresh-clone build and link checks. |
| T10.3a | ☑ PDF published on main | The final [main.pdf](main.pdf) is tracked on `origin/main`, last updated in commit `b85cd6b`. |
| T10.3b | ☐ Release tag open | The checkout has no tags. The [release report](qa/reports/07-release-check.md) verifies the PDF and tracked files. |
| T1.9, T9.3, T10.4, T20.11 | ☐ Human checks open | Browser checks and the user's page-by-page sign-off remain open. See the [QA sign-off lines](qa/reports/06-final-qa-super.md) and [Hebrew claim trace](writer/claim-trace.md). |

## S1: Requirements
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T1.1 | 12 or more verified sources → `references.bib` (IEEE) + `writer/sources-notes.md` | writer-se | 29 entries; every DOI resolved, every URL HTTP 200 | ☑ |
| T1.2 | Chart style guide + `python/ct_style.py` + palette swatch PNG | art-se | `python python\palette_swatch.py` writes `docs/screenshots/palette-swatch.png` | ☑ |
| T1.3 | CLS feasibility study + tests t1–t5 + fonts | fix-se | t5 builds; `pdffonts` shows only Playfair, Rubik and LM Math | ☑ |
| T1.4 | Acceptance criteria per QA family | qa-se | `qa/acceptance-criteria.md` v1.1, 103 criteria | ☑ |
| T1.5 | Replace the Playfair instances with official static OFL files (Reserved Font Name) | fix-se | `fonts/SOURCES.md` SHA-256; t5 rebuilds | ☑ |
| T1.6 | Merge into PRD v1.0 | master-se | PRD has §1–§10 | ☑ |
| T1.7 | Red team the PRD (4 reviews) → review log → PRD v1.1 | master-se | 32 findings logged in PRD §10 | ☑ |
| T1.7b | Acceptance criteria v1.2 (red-team items) | qa-se | 112 criteria | ☑ |
| T1.8 | The user answers Q-A…Q-F | user | Answers recorded in PRD v2.0 §3 + UD-1…UD-8 | ☑ |
| T1.9 | ~~BIPA~~ dropped (UD-7). GDPR Art. 9 wording on EUR-Lex: verify in a browser before the final build (now a secondary risk) | user | Confirmed, or entry adjusted | ☐ |

## S2: CLS (fix-se)
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T2.1 | Skeleton on `book` oneside + geometry 15.0 cm + fonts by path + `\tracinglostchars=3` + babel `bidi=basic` (v0.1) | fix-se | Test page; `pdffonts` | ☑ |
| T2.2 | `hebrewpage`, Hebrew heading → Rubik, `\pct`, `\usd`, `\ils` (v0.2) | fix-se | The ch. 14 check page renders correctly (viewed as an image) | ☐ |
| T2.3 | Headings in Playfair (lining numerals), chapter opener, TOC, lists (v0.3) | fix-se | TOC page image | ☑ |
| T2.4 | Tables (booktabs, ivory header), captions, stat card, pull quote, `\assumption`, TikZ keys (v0.4) | fix-se | Demo page image | ☑ |
| T2.5 | TikZ style-key list → fix-se | art-se | REQUEST sent with the key names + values | ☑ |
| T2.6 | Cover, inset banner (shipout hook), footer with page number, `\frontmatter`/`\mainmatter`, `\FloatBarrier`, palette-only hyperref (v0.5) | fix-se | 3-page demo: cover with no footer, banner elsewhere | ☐ |
| T2.7 | biblatex IEEE + `\urlstyle{same}` + command list + full example (v1.0) | fix-se | Example builds clean with the 4 commands | ☑ |
| T2.8 | `TEXTWIDTH_IN = 5.906` (15.0 cm) + a fixed canvas, no `bbox tight`, fonttype 42, no fallback (RT-A8, RT-Q4) | art-se | Every figure PDF is exactly 15.0 cm wide; `pdffonts` clean | ☑ |

## S3: QA skills (fix-se writes, qa-se supplies the criteria)
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T3.1 | `qa-super` (runs all families in the book's order, merges reports) | fix-se | Runs on the T2.7 example | ☐ |
| T3.2 | `qa-BiDi` (renders the Hebrew page to PNG; checks B1–B10) | fix-se | Catches a planted reversed word | ☐ |
| T3.3 | `qa-table`, `qa-img`, `qa-code` | fix-se | Each runs on the example | ☐ |
| T3.4 | `qa-typeset` (log: overfull > 1 pt, undefined, missing char), `qa-infra` (files, fresh clone), `qa-cls-version` | fix-se | Each runs on the example | ☐ |

## S4–S5: Skeleton and outline
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T4.1 | `main.tex` (cover fields, front matter, `\input` of 10 chapters, bibliography) | master-se | Compiles | ☑ |
| T4.2 | Chapter stubs `chapters/01-intro.tex` … `chapters/10-conclusion.tex` + `chapters/00-summary-he.tex` | writer-se | Compiles to 10 titled chapters + the Hebrew summary | ☑ |
| T5.0 | Claim-trace table: every statistic with its quote and page (R-13) | writer-se | qa-se spot-checks 5 | ☑ |
| T5.1 | `writer/outline.md`: sections, the claim each proves, its sources, page budget | writer-se | master-se approves against PRD §6 | ☑ |
| T5.2 | `python/data/assumptions.csv`: every financial assumption (prices, CAC, churn, costs), one source of truth | writer-se proposes → art-se owns the file | Every number in ch. 5 and 8 traces to a row | ☑ |

## S6: Figures (art-se)
| ID | Figure | Chapter | Tool | Status |
|---|---|---|---|---|
| T6.1 | F1 TAM/SAM/SOM nested shapes, not to scale, one year per label | 2 | Python/TikZ | ☐ |
| T6.2 | F2 Positioning map (axes from verified vendor columns) | 3 | Python | ☐ |
| T6.3 | F3 Scan + garment specs + fit preference → size data flow | 4 | TikZ | ☐ |
| T6.4 | F4 Roadmap Gantt strip (6 rows) | 7 | TikZ | ☐ |
| T6.5 | F5 5-year projection + break-even (two panels) | 8 | Python | ☐ |
| T6.6 | F6 Sensitivity: break-even month vs. return-reduction effect | 8 | Python | ☐ |
| T6.7 | F7 Risk heat matrix | 9 | TikZ | ☐ |
| T6.8 | Ch. 1 stat cards (no chart unless ≥ 4 comparable sourced values) | 1 | CLS `statcard` | ☐ |

Check for every figure: the style-guide §8 checklist, viewed inside the built PDF.

## S7: Chapters (writer-se), in this order
| ID | File | Pages | Status |
|---|---|---|---|
| T7.1 | `01-intro.tex` | 3 | ☐ |
| T7.2 | `02-market.tex` | 4 | ☐ |
| T7.3 | `03-competition.tex` | 3 | ☐ |
| T7.4 | `04-product.tex` | 4 | ☐ |
| T7.5 | `05-business-model.tex` | 3 | ☐ |
| T7.6 | `06-gtm.tex` (funnel table + pilot design) | 2 | ☐ |
| T7.7 | `07-operations.tex` | 2 | ☐ |
| T7.8 | `08-finance.tex` (formula (1), assumptions table, sensitivity) | 3 | ☐ |
| T7.9 | `09-risks.tex` | 2 | ☐ |
| T7.10 | `10-conclusion.tex` | 1 | ☐ |
| T7.11 | `00-summary-he.tex` (Hebrew, RTL, exactly 1 page; written **last**) | 1 (front) | ☐ |

Check for every chapter: it compiles, it is within ±1 page of budget, every claim is `\cite`d or `\assumption`, and no forbidden command appears (T3).

## S8–S10: QA, red team, submission
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T8.1 | Full build + `qa-super` round 1 → `qa/reports/01-*.md` | master-se builds, qa-se runs | Report filed | ☐ |
| T8.2 | Fix loop until no blocker or major findings remain | owners per finding | The re-check by qa-se passes | ☐ |
| T9.1 | Red team the PDF from a fresh session (book Prompt 9) | qa-se | 10 weakest points, each with page and quote | ☐ |
| T9.2 | Log each one Adopted/Rejected in PRD §10; fix the adopted ones | master-se | Review log updated | ☐ |
| T10.1 | README: build, MiKTeX package list, skills list + files, structure | master-se | FS8, S3 pass | ☑ |
| T10.2 | Fresh-clone reproducibility build | qa-se | Same page count (FS6) | ☑ |
| T10.3a | Publish the final `main.pdf` on `main` | master-se | `git ls-tree origin/main -- main.pdf` shows the final PDF | ☑ |
| T10.3b | Create a release tag | master-se | Release tag exists on `origin` | ☐ |
| T10.4 | The user's own page-by-page look (book §19.5 #5–6) | user | Sign-off | ☐ |

## v2.0: tasks from the user's answers (PRD rows UD-1…UD-8)
| ID | Task | Owner | Check | Status |
|---|---|---|---|---|
| T20.1 | IL-R1: official Amendment 13 sources, Israeli e-commerce/apparel size, the Consumer Protection cancellation right, the Israeli platform mix, MySize origin → bib + claim-trace | writer-se | Every entry opened and verified; official texts for the law | ☑ |
| T20.2 | IL-O1: outline for Israel → Europe; changed assumption rows sent to master-se | writer-se | Outline matches PRD v2.0 §6 | ☑ |
| T20.3 | IL-M1: apply the Israel rows to `assumptions.csv`; rerun `model.py`; funnel check green; new ask | art-se | exit 0, deterministic, deltas reported | ☑ (master-se, exception E-1; art-se to review) |
| T20.4 | JetBrains Mono (official static, OFL) into `fonts/` + SHA-256 in SOURCES.md | fix-se | Hash recorded; `pdffonts` on the code page | ◐ |
| T20.5 | `pythonbox` env in the CLS (reads the real file, LTR, ivory, line numbers) | fix-se | Test page PNG | ☐ |
| T20.6 | Appendix A script: one chart script, ≤ 50 lines, readable, runnable | art-se | `python python\<script>.py` writes its figure | ☑ |
| T20.7 | The cover via `main.tex` fields (names, sg00ha11, course 875523402, lecturer, date, **no IDs**) | master-se | qa C1 + the ID grep | ☐ |
| T20.8 | Acceptance criteria v1.3 (code box, fonts whitelist, cover/no-ID, legal, Israel numbers) | qa-se | Version bump | ☑ |
| T20.9 | QS1: `qa/skill-specs.md`, a spec for each of the 8 skills → input to T3.x | qa-se | 8 specs with commands and criteria IDs | ☑ |
| T20.10 | QS2: 12 helper scripts in `qa/scripts/` (tested on t5 + planted defects) → fix-se copies them into the skills | qa-se | Each catches its planted defect | ◐ |
| T20.11 | Re-check the Hebrew quotes in claim-trace §G (IL01–IL25) against the PDFs (they were transcribed from page images) and, if possible, open the gov.il PPA pages on Amendment 13/biometrics in a browser (the agents got HTTP 403) | user | Quotes confirmed | ☐ |

- [ ] writer-se (when online): references.bib line ~393 has "(in Hebrew)" typed inside title: delete it and add `language = {hebrew}` (rule: PRD 5.x Bibliography, docs/cls-commands.md section 9). Check every other Hebrew-language source the same way (e.g. Amendment 13).

## 2026-11-21: prompt 06 resumed
- ☑ Model rebuilt (cost lines, half-year billing, Europe-year-3); text, Hebrew summary, figures updated; ask $3.9M (PLAN D-3).
- ☑ Final qa-super + re-check: 0 blockers; accepted items in PLAN D-4.
- ☐ T9.3 user: check GDPR Art. 9 and Hebrew quotes in a browser (T1.9, T20.11).
