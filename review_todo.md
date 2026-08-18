# Review TODO — DEM

Generated 2026-05-20. Doc Health 11.8 (failed) · Code Review 43.0 (failed).

Published to the ProjectAssessment dashboard: reports #41 (doc) / #42 (code).

## P1 — Hygiene
- [ ] **Add a `.gitignore`** (Python) — there is none today.
- [ ] **`git rm --cached`** the cruft: `DEMutil.pyc`, `__pycache__/`, `output.log`, `sysout.log`, `.idea/`.
- [ ] **Add a pinned `requirements.txt`** declaring GDAL + numpy (currently undeclared despite usage).

## P2 — Tests & framework docs
- [ ] Add a couple of **pytest** cases over `hsv_merge.py` and `DEMutil.py`.
- [ ] Add **TESTING.md**, **CHANGELOG.md**, and **DECISIONS.md** (capture the GDAL / colour-merge algorithm choices).

## Strengths
- Clear, useful README with install/setup section.
- No tracked secrets; small, readable modules (max 234 lines); 0 TODO.
