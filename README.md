# routine

Diet, routine, and habit graph dashboard. Static GitHub Pages site. Data lives in this repository under `data/`; there is no runtime CORS call.

Routine plans and rules live in `docs/coding.md` and `docs/diet.md`.

## Repository facts

- **Visibility:** public
- **Default branch:** `main`
- **Merge:** squash only; one human approval
- **Security:** see [`docs/security.md`](docs/security.md)
- **Bootstrap record:** [`infra/config/bootstrap.json`](infra/config/bootstrap.json)

## Build

```bash
python3 scripts/build.py --database . --out dist
```
