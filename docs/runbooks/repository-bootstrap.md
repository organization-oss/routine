# Repository bootstrap

Status: **staged locally**. GitHub-side rulesets and secret scanning are applied
after the repository exists.

## Baseline

- Default branch: `main`
- Merge: squash only; linear history; delete branch after merge
- Required review: 1 human approval
- Force push and branch deletion: denied
- Tags: `v*` protected
- Secret scanning and push protection: GitHub native
- Code owners: `.github/CODEOWNERS`
- Public repositories carry public data only
- Routine data lives in `gardusi-gustavo/routine` and arrives by PR

## Machine record

See `infra/config/bootstrap.json`.

```json
{
  "repository": "organization-oss/routine",
  "default_branch": "main",
  "required_approvals": 1,
  "squash_merge": true,
  "linear_history": true,
  "secret_scanning": "pending",
  "tag_pattern": "v*"
}
```
