INTEGRATIONS
============

Summary
- No external cloud APIs or third-party services explicitly referenced in top-level files.

Evidence
- Code files are local scripts (`camera.py`, `scripts/convert_models.py`) and TeX papers.

Potential Integrations
- Model hosting or registry (S3, Hugging Face) if model artifacts are large.
- CI for automated checks and package publishing.

Recommendations
- Document any external endpoints or model download sources.
- Add credentials/secret management notes if integrations are introduced.
