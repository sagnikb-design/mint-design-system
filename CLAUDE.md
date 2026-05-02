# Mint Design System — Claude Instructions

## Auto-update rule: LAST_UPDATED

**Before every `git push`, update the `LAST_UPDATED` constant in `index.html` to the current date AND time.**

```js
const LAST_UPDATED = 'YYYY-MM-DDTHH:MM';
```

Steps:
1. Get today's date + current time in `YYYY-MM-DDTHH:MM` format (24h)
2. Replace the value in `index.html`
3. Stage and include in the commit

---

## MD file versioning rule

The `VERSION` constant in `index.html` (`const VERSION = 'v0.10'`) controls the filename of downloaded MD files (`mint-ds-invest-v0.10.md`).

**This version should only be bumped when changes are made to `design-system.md` or `typography-rules.md` — NOT for website/UI changes.**

### Version format: `vMAJOR.MINOR`

| Change type | Action | Example |
|-------------|--------|---------|
| Major release (new token category, breaking change) | Bump MAJOR, reset MINOR to 00 | v0.10 → v1.00 |
| New tokens added or token values changed | Bump MINOR by 1 | v0.10 → v0.11 |
| Documentation wording / rules updated | Bump MINOR by 1 | v0.11 → v0.12 |
| Website/UI changes only | No version bump | stays v0.10 |

### When bumping the version:
1. Update `const VERSION = 'vX.XX'` in `index.html`
2. Update the `> **Status:** ...` line at the top of `design-system.md`

---

## Font weight rule

**Never output or document font weight 535.** Groww Sans Medium may appear as 535 in variable font exports from Figma. Always replace with 500. This applies to any generated code, documentation, or token values.

## Commit messages

**Never include a Co-Authored-By line.** Keep commit messages concise and clean.

---

## Project info

- **Repo:** github.com/SagnikBagchi23/mint-design-system
- **Live URL:** https://mint-design-system.vercel.app
- **Server:** runs locally at http://localhost:3333 (`python3 -m http.server 3333` from the project dir)
- **Current VERSION:** v0.10 (MD downloads only — website version is separate)
- **Git email:** sagnikb@groww.in
