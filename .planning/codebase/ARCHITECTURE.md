ARCHITECTURE
============

Overview
- Single-repo layout combining research artifacts, scripts, and utilities.
- Responsibilities: capture (`camera.py`), model conversion (`scripts/convert_models.py`), manuscript (`paper.tex`).

Components
- Capture: `camera.py` — likely handles video/image acquisition.
- Model tooling: `scripts/convert_models.py` — converts or prepares model binaries.
- Docs: LaTeX files (`paper.tex`, `paper_en.tex`).

Recommendations
- Split runnable components into a `src/` package for importability.
- Add a small CLI entrypoint if tools are reused programmatically.
