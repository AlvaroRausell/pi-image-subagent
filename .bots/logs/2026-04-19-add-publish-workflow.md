# Session Log: add-publish-workflow

## 2026-04-19

- Started session on topic: add-publish-workflow
- Decision: Added `.github/workflows/publish.yml` to publish the npm package from version tags and create/update the matching GitHub release automatically.
- Decision: Kept the workflow tag-driven and added manual dispatch support for retrying an existing tag.
- Result: Repository now documents the release flow and required `NPM_TOKEN` secret; actual publishing still depends on GitHub secrets being configured.
