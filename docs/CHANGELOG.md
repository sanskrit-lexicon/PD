_Created: 31-07-2026 · Last updated: 14-12-2026_

# Changelog

All notable changes to **PD** are documented in this file. (Moved to `docs/` by R7 —
see `DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md` alongside.)

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed
- **No links into private repositories from this public repo** (30-11-2026, H7574): the
  fig5 provenance row had pointed at the A68 visualisation catalogue in the private ops
  monorepo (dead for every public reader, and a privacy leak of a private path). Repointed to
  the public csl-atlas targets it derives from —
  [`data/pd/`](https://github.com/sanskrit-lexicon/csl-atlas/tree/main/data/pd),
  [`scripts/build_a68_figures.py`](https://github.com/sanskrit-lexicon/csl-atlas/blob/main/scripts/build_a68_figures.py)
  and [`scripts/a68_figures/`](https://github.com/sanskrit-lexicon/csl-atlas/tree/main/scripts/a68_figures)
  (builder + review gallery). Same class removed from [`../front_matter/ES.md`](../front_matter/ES.md)
  (`PD_COMPOUND_RULE_17-10-2026.md` now cited by name, not by private URL) and
  [`AGENTS.md`](AGENTS.md) (module-spread census, ops-monorepo path named as internal);
  `parse_pd_frontmatter.py` fixed in the same change so the ES.md link cannot regrow.
  Remaining outbound private links in this repo: **0**.
- **Bughunt 14-12 LOW debt closed — L1–L3** (14-12-2026): `run_ocr.py --only` resolved
  uppercase PDF names to a doubled `.pdf.pdf` and skipped them silently — the post-resolution
  extension check was case-sensitive, now `.lower()` (verified `GA.PDF → front_matter/GA.PDF`,
  lowercase/stem behavior unchanged); the three identity no-op correction rows deleted
  (`"ani."→"ani."`, `"AustroAs."→"AustroAs."` in `run_ocr.py`, `\bAITKEN\b→AITKEN` in
  `parse_pd_frontmatter.py`); the one-off bake-off probes lost their machine-pinned
  `C:\Users\user\…` paths — defaults are now `~/Documents/GitHub/…` with `PWG_PREFACES_DIR` /
  `PD_GH_BASE_DIR` env overrides. L4 + M1 stay report-only (spine-owned: the
  github-spine changelog guards). Gates: `compileall` clean, `check_frontmatter_pack.py`
  4/4 PASS.

### Added
- **Nightly bug-hunt report — 0 HIGH, 2 MEDIUM, 4 LOW** (14-12-2026): full static sweep of
  `.github/scripts/` + `.github/workflows/` with live probes, landed at
  [`BUGHUNT-FINDINGS-PD-14.12.2026.md`](../BUGHUNT-FINDINGS-PD-14.12.2026.md). Re-confirms
  live that `changelog-lint.yml` still fails open (root-only changelog lookup vs this repo's
  `docs/` changelog — spine fix still owed, see Changed 31-10-2026); newly reported: probe
  files named `test_*.py` break pytest collection (0 test functions anywhere, 2 import
  errors → red run), plus 4 LOW (uppercase `--only` PDF names resolve to a doubled
  `.pdf.pdf` and skip silently, identity no-op correction rows in two scripts,
  machine-pinned `C:\Users\user\…` paths in the one-off probes, space-less `##[1.2.3]`
  headings invisible to the released-heading guard). No auto-fixes: no HIGH findings.
- **`front_matter/AA.md` + `AA.tsv` — Additional Abbreviations (p. CXXVIII)** (10-11-2026,
  H7970): one-page collated transcription from the pinned IA vol. 1 scan (verified scan
  leaf 139 = `page/n139.jpg`), 37-entry structured table, manifest row + README coverage.
  Pre-existing defect recorded with it: the vol.-1 manifest's printed-page↔leaf rows for
  the Index-of-Works block sit up to two leaves early (verified head chain CXXIV=135 …
  CXXVII=138 vs manifest `CXXVII 136`); the per-row IW audit is owed separately.

### Changed
- **Root `.gitignore` restored** (31-10-2026, 2fd9d7a — R7 escape hatch): release 0.2.0
  (9811a4a) had parked it in `.github/`, whose scope covers that dir only, so root-level
  `__pycache__/` noise returned; root is back to 5 files + 3 dirs. Docs-truth caveat: the
  changelog guards (`changelog_duplicate_bullets.py`, `changelog_released_headings.py`)
  still resolve CHANGELOG.md at the repo root only, so `changelog-lint.yml` fails open as
  a permanent no-op until the `github-spine/changelog_guard/` template learns the `docs/`
  location.

## [0.2.0] - 2026-10-31

### Changed
- **Convention files moved, root now 4 files + 3 dirs** (31-10-2026, GLM 5.3 Flash, MG
  ruling — R7 in [`DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md`](DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md)):
  `SECURITY.md`, `LICENSE`, this `CHANGELOG.md` and `AGENTS.md` → `docs/`;
  `.gitignore` and `.pre-commit-config.yaml` → `.github/`. Caveats parked to MG: the
  `.github/.gitignore` scope covers only `.github/` (root-level `__pycache__/` noise
  returns — H5604's repo-wide ignore no longer functions from there), `pre-commit` needs
  `-c .github/.pre-commit-config.yaml`, and the changelog guards look for the changelog
  at the repo root only — until the `github-spine/changelog_guard/` deploy template
  learns the `docs/` location they fail open (no-op) for this repo.
- **Folder nesting follow-up** (31-10-2026, GLM 5.3 Flash, MG ruling after PR #31 landed — R6 in
  [`DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md`](DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md)):
  `figures/` and `PRESS/` dissolved into `docs/` (the citation-mass SVG and the
  [`OUTLOOK_2003-12-01_KABRA_DICTIONARYAHA.md`](OUTLOOK_2003-12-01_KABRA_DICTIONARYAHA.md)
  press witness), and `scripts/` nested as [`../.github/scripts/`](../.github/scripts) with
  `changelog-lint.yml` repointed — the repo root is down to 10 files + 3 dirs. Uprava
  deep links (`scripts/run_ocr.py`, the 10 `PRESS/` links) re-repointed in the same open
  Uprava PR.
- **Root restructure** (31-10-2026, GLM 5.3 Flash, 5 MG grill rulings — record in
  [`DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md`](DECISIONS_ROOT_RESTRUCTURE_2026-10-31.md)):
  the 30 root files are down to 10 — 19 front-matter files (five KoshaSHRI PDFs + their
  `.md`/`_ocr.md` transcriptions, `ES.md`, `IW.md`, `IW.tsv`, `PREFACE.md`) moved into
  [`../front_matter/`](../front_matter) with `pref_manifests/` →
  [`../front_matter/manifests/`](../front_matter/manifests); comparison reports, the PWG bake-off
  artifacts, `HANDOFF_OCR_PD.md`, `about.md`, `aboutDictionary.md` and `RIGHTS.md` into
  `docs/`; the four root scripts and the probes (`tests/` → `../.github/scripts/tests/`) into
  [`../.github/scripts/`](../.github/scripts). Paths fixed in the same change: `run_ocr.py` resolves bare
  `--only` names against `front_matter/` and writes siblings there,
  `parse_pd_frontmatter.py` emits into `front_matter/`, and
  `compare_pwg_a_vs_b.py`'s output dir is no longer a hardcoded `C:\Users\...` path
  (now repo-relative). External deep links repointed in Uprava; one-line link-repair PRs
  opened on PWG/PWK `prefaces/METHODS.md`.
- **README refresh** (31-10-2026, GLM 5.3 Flash): repo map completed — comparison reports named,
  [`../.github/scripts/tests/README.md`](../.github/scripts/tests/README.md) probes, `.github/scripts/` changelog guards, `HANDOFF_OCR_PD.md` and
  `CITATION.cff` listed; new **CI** section documenting the four workflows (`validate`,
  `f821-gate`, `changelog-lint`, `dependabot-auto-merge`); `extract_html_pref.py` + the PE/BUR
  manifests described; remaining absolute self-links converted to relative links; knowledge-page
  line notes the 8 evidence-labelled sections.

### Added
- **Citation-mass flow figure** (31-10-2026, GLM 5.3): `docs/a68_fig5_citation_flow.svg` +
  README section *Where the citation mass goes* — 398,359 siglum occurrences → primary /
  structural / secondary → 118 DCS-covered works (88,929; 25.2 % of primary) vs residue
  (264,583). Deterministic render from the csl-atlas builder (cross-check gate), stage
  labels per the MG pass-3 review (H7560); section sits before *About the dictionary*
  per the H7574 placement.
- **Sourced knowledge page** (24-10-2026, DeepSeek Flash `deepseek-flash`; grown since — 8 sections
  as of 30-10-2026): `PD_KNOWLEDGE.md` —
  8 sections, each carrying an evidence label (`observed` / `derived` / `inferred` / `reviewed`);
  the canon ledger with every base that has been quoted and its 118/N; three verbatim entry exhibits
  with full loci; the do-not-quote list; a 10-row verification checklist. Every outbound link is
  public — 0 links into private repositories, 0 internal handoff IDs.
- **Essay + Index of Works front matter** (H6945, DeepSeek v4.1 Flash): `ES.md`
  (pp. I-XXVIII), `IW.md` (pp. LXXXIX-CXXVII), `IW.tsv` (subject-code × siglum
  index) and `parse_pd_frontmatter.py`, transcribed from the 2023-06-17 Internet
  Archive vol. 1 scan with SHA-256 pinning; manifest at
  `front_matter/manifests/pd_vol1_frontmatter_manifest.tsv`. No dictionary `.txt` touched.

- **Preface (pp. V–VI)** transcribed from the archive.org scan of Vol. 1 (1976),
  leaves 8–9, as [`PREFACE.md`](https://github.com/sanskrit-lexicon/PD/blob/main/front_matter/PREFACE.md)
  (Tesseract 5.5.3 `eng` base, manual collation against the page images; printed
  defects retained, damaged sorts restored where unambiguous). This is the one
  front-matter section that was not among the five KoshaSHRI PDFs.

## [0.1.0] - 2026-07-31

### Added
- **Initial changelog** (H2012 Phase F residual, Grok 4.5 `grok-4.5`): records current
  repository state after 7 commits since first recorded commit (2026-07-21). Historical
  detail was not reconstructed commit-by-commit; see `git log` for the full trail.

_Dr. Mārcis Gasūns_
