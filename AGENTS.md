# Agent contract

- The site is static. No server, no runtime database call.
- Read data from the local `data/` directory at build time only.
- Never add secrets or personal data.
- Never edit data outside a pull request.
- Keep the build deterministic.
