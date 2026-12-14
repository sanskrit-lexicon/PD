# BUGHUNT-FINDINGS-PD-14.12.2026.md

_Nightly bug hunt, 2026-12-14 (MG ruling 26-09-2026: nightly, one repo, auto-fix HIGH)._
_Scope: repo CODE — `.github/scripts/` (~2.5k lines Python), `.github/workflows/` (6 YAML), `.github/scripts/tests/`. Vendored copies, lockfiles, PDFs/OCR data giants skipped._
_Method: full read of all 10 Python files + all 6 workflows, pattern sweep (secrets, swallowed errors, dead wiring, off-by-one), every finding re-verified with a live probe in this working tree._
_Elapsed: ~7 min wall (hunt start ≈12:48, report live on main 12:55 +0300). Model: GLM-5.3-Flash (zai-coding-plan/glm-5.3-flash)._

**Bottom line: 2 MEDIUM, 4 LOW, 0 HIGH. No auto-fixes fired (Phase 3 requires HIGH); no credential/infra findings → no GTD row minted.**

---

## MEDIUM

### M1 — Changelog guards are permanently green in this repo (dead CI contract)

Both guards in [`.github/workflows/changelog-lint.yml`](https://github.com/sanskrit-lexicon/PD/blob/main/.github/workflows/changelog-lint.yml) scan **only the repo root** for `CHANGELOG.md` / `changelog.md` / `Changelog.md` ([`changelog_duplicate_bullets.py` L90, L216-222](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/changelog_duplicate_bullets.py#L90), [`changelog_released_headings.py` L88, L227-231](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/changelog_released_headings.py#L88)) — but this repo's changelog lives at [`docs/CHANGELOG.md`](https://github.com/sanskrit-lexicon/PD/blob/main/docs/CHANGELOG.md) (moved there by the R7 root restructure, 31-10-2026).

**Live evidence (ran in this tree):**

```
$ python3 .github/scripts/changelog_duplicate_bullets.py
no changelog found in /Users/mac/Documents/GitHub/PD — nothing to check   (exit 0)
$ python3 .github/scripts/changelog_released_headings.py
no changelog found in /Users/mac/Documents/GitHub/PD — nothing to check   (exit 0)
```

Every CI run shows two green checks that verify **nothing**: the exact failure classes the workflow documents (Systema-Sanscriticum#793 52× bullet fan-out; Uprava `10f3d731` deleted a released `## [0.190.8]` after tagging) can never be caught in PD. `docs/CHANGELOG.md` has real release sections (`[0.2.0]`, `[0.1.0]`) the guards would have actual work to do on.

**Provenance:** this defect is already recorded in [`docs/CHANGELOG.md`](https://github.com/sanskrit-lexicon/PD/blob/main/docs/CHANGELOG.md) (Changed, 31-10-2026, R7 entry) — the live probe confirms it still fails open 6 weeks later, so it stays on the books here as re-verified, not newly found.

**Fix path (report-only — MEDIUM, and spine-owned):** the workflow header forbids per-repo forks ("Both scripts are copies of github-spine/changelog_guard/ — edit them there and re-run the deploy"). The fix belongs in the spine (accept a path argument / fall back to `docs/CHANGELOG.md`) or in `Uprava/tools/cologne_batch_deploy.py` templating the lookup names per repo.

### M2 — pytest discovery is broken by probe files named `test_*.py`; the "suite" asserts nothing

[`.github/scripts/tests/`](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/tests/README.md) holds three `test_*.py` files that are documented one-off probes ("run them from the repo root: `python .github/scripts/tests/test_columns.py`") — but the naming makes every pytest invocation try to collect them:

**Live evidence (ran in this tree):**

```
$ python3 -m pytest .github/scripts/tests/ -q
ERROR collecting test_columns.py — ModuleNotFoundError: No module named 'pytesseract'
ERROR collecting test_italic.py  — ModuleNotFoundError: No module named 'pytesseract'
Interrupted: 2 errors during collection — 0 tests ran   (non-zero exit)
$ grep -c "def test" .github/scripts/tests/*.py
0 / 0 / 0        # zero test functions in all three files
```

Drift already proves the probe-copy pattern wrong: [`test_columns.py` L15](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/tests/test_columns.py#L15) filters single chars against `'IAa'`, while the shipped [`run_ocr.py` L94](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/run_ocr.py#L94) uses `"IAaOo"` — the "tests" test a copy that no longer matches the code. CI ([`validate.yml`](https://github.com/sanskrit-lexicon/PD/blob/main/.github/workflows/validate.yml)) runs only `compileall`, so nothing gates on these files either way.

**Fix (report-only — MEDIUM):** rename to `probe_*.py` (or drop a minimal `pytest.ini` with `norecursedirs`/`python_files` scoping) so a plain pytest run doesn't go red on collection.

---

## LOW

### L1 — `run_ocr.py --only` corrupts a resolved uppercase-extension path (silent skip)

[`run_ocr.py` L799-809](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/run_ocr.py#L799-L809): the final `if not pdf.endswith(".pdf"): pdf = pdf + ".pdf"` (L808-809) is **case-sensitive** and re-checks the path *after* it was resolved against `front_matter/`. For an uppercase-named file (`--only GA.PDF`): L801's `lower()` check skips appending, resolution finds the real `front_matter/GA.PDF`, then L808 appends anyway → `front_matter/GA.PDF.pdf` → `process_pdf` prints `Skipping …, not found.` and continues silently.

**Live evidence (simulated the exact L800-809 conditionals):** `GA.PDF` resolves to `GA.PDF.pdf`. The L801-802 ternary is also fully redundant with L808-809. No impact on the current all-lowercase PDF set; fix is `.lower().endswith` at L808 (or delete the redundant pair). Report-only (LOW).

### L2 — Dead no-op correction rows (config that corrects nothing)

Identity mappings that suggest corrections but change nothing:
- [`run_ocr.py` L60](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/run_ocr.py#L60) `"ani.": "ani."` and [L65](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/run_ocr.py#L65) `"AustroAs.": "AustroAs."` in `IAST_TOKEN_MAP`;
- [`parse_pd_frontmatter.py` L153](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/parse_pd_frontmatter.py#L153) `(r"\bAITKEN\b", "AITKEN")` in `CORRECTIONS`.

Harmless (wasted cycles, reader confusion about what is actually corrected). Report-only (LOW).

### L3 — Machine-pinned Windows paths in one-off probes

[`compare_pwg_a_vs_b.py` L24](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/compare_pwg_a_vs_b.py#L24) pins `C:\Users\user\Documents\GitHub\PWG\prefaces` (→ `SystemExit: missing scan` on any other box) and [`extract_html_pref.py` L16-19](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/extract_html_pref.py#L16-L19) pins four `C:\Users\user\…` output dirs. Both are README-documented one-off bake-off probes; portability-only. Report-only (LOW).

### L4 — Released-heading guard regex misses space-less `##[1.2.3]` headings (spine code, no live impact here)

[`changelog_released_headings.py` L94](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/changelog_released_headings.py#L94) requires whitespace after `##` (`^##[ \t]+`), while the sibling script's own docstring ([`changelog_duplicate_bullets.py` L69-70](https://github.com/sanskrit-lexicon/PD/blob/main/.github/scripts/changelog_duplicate_bullets.py#L69-L70)) says org changelogs may legitimately omit the space (`##[1.0.0]`) — such headings would be invisible to this guard. PD's `docs/CHANGELOG.md` uses spaced headings, so zero impact today; noting for the spine owner alongside M1.

---

## What verified green

- `python3 -m compileall -q .` → exit 0 (mirrors [`validate.yml`](https://github.com/sanskrit-lexicon/PD/blob/main/.github/workflows/validate.yml)).
- `python3 .github/scripts/check_frontmatter_pack.py` → all 4 PASS (AA.md↔AA.tsv parity 37 entries, manifest row, README links, provenance pin).
- Secrets sweep (py/yml/yaml/md/cff for api-key/secret/password/token/AKIA/ghp/PEM patterns): **no committed secrets** — only `secrets.GITHUB_TOKEN` workflow references.
- `parse_pd_frontmatter.py` leaf-offset residual near the IW block end is **known and documented in-file** (L51-54, H7970) — not re-reported as a new finding.
- No stenogrammy/ paths in this repo; 152-FZ fences not engaged.

## Phase 3 disposition

- **0 HIGH code bugs** → no auto-fix attempted (max-3 budget untouched).
- **0 HIGH credential/infra findings** → no GTD `@DO` row minted.
- M1's fix is spine-owned (fleet deploy contract forbids per-repo forks) — recorded here and in the changelog bullet.

---

_Report: [`BUGHUNT-FINDINGS-PD-14.12.2026.md`](https://github.com/sanskrit-lexicon/PD/blob/main/BUGHUNT-FINDINGS-PD-14.12.2026.md) (this file) · Hunt: GLM-5.3-Flash (zai-coding-plan/glm-5.3-flash), 2026-12-14._

_Dr. Mārcis Gasūns_
