# Security

## Reporting

Use GitHub private vulnerability reporting for `gardusi-gustavo/routine`.
Do not open a public issue for a secret exposure.

## Rules

- No secret is committed. Secrets live in local env files, the system keyring,
  or GitHub Environments.
- Public repositories contain public data only.
- `private` is never mirrored to a public destination and is never cloned
  locally.
- Data changes arrive by PR with human approval and squash merge.
- Exposed credentials are rotated, removed from active use, and untracked. Git
  history is not rewritten.
