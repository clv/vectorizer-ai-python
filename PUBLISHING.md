# Publishing

Python package: `vectorizer-ai`

Publishing uses PyPI Trusted Publishing from GitHub Actions. Configure a pending trusted publisher in PyPI with:

- Owner: `clv`
- Repository: `vectorizer-ai-python`
- Workflow: `publish.yml`
- Environment: `pypi`

After that, push a SemVer tag such as `v1.0.0`. The workflow builds the source distribution and wheel, publishes to PyPI without a long-lived API token, and creates a GitHub release with the built artifacts.
