# iru-oasdiff

This repository monitors the Iru API specification at `https://api-docs.iru.com/api/v2/openapi.json`.

A GitHub Actions workflow runs daily at 19:17Z. It compares the live spec with the committed `openapi.json`. On a change, it commits the new snapshot and opens an issue with the oasdiff changelog.

To run the workflow manually, run `gh workflow run monitor.yml`.
