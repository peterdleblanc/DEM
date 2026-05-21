# Review TODO — DEM

Generated 2026-05-18. Doc Health 11.8 (failed) · Code Review 43.0 (failed).

## P1 — Hygiene
- [ ] Add a `.gitignore` (Python).
- [ ] `git rm --cached DEMutil.pyc __pycache__ output.log sysout.log .idea` — stop tracking build/IDE cruft.
- [ ] Add a pinned `requirements.txt` (GDAL, numpy).

## P2 — Tests & docs
- [ ] Add pytest cases over `hsv_merge.py` and `DEMutil.py`.
- [ ] Add `CHANGELOG.md`, `TESTING.md`, `DECISIONS.md` (capture GDAL/algorithm choices).

## Strengths
- Clear, useful README with install steps. No tracked secrets. Small, readable modules.
