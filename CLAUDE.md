# Mint Design System — Claude Instructions

## Auto-update rule: LAST_UPDATED

**Before every `git push` to this repo, update the `LAST_UPDATED` constant in `index.html` to today's date.**

The constant is on this line:
```js
const LAST_UPDATED = 'YYYY-MM-DD';
```

Steps:
1. Get today's date in `YYYY-MM-DD` format
2. Replace the date value in `index.html`
3. Stage the change (`git add index.html`)
4. Include it in the commit before pushing

This ensures the "Updated YYYY-MM-DD" label in the header always reflects the most recent deployment.

## Project info

- **Repo:** github.com/SagnikBagchi23/mint-design-system
- **Live URL:** https://mint-design-system.vercel.app
- **Server:** runs locally at http://localhost:3333 (`python3 -m http.server 3333` from the project dir)
- **Version:** v0.10 — bump `VERSION` constant in `index.html` for new releases
- **Git email:** sagnikbagchi2301@gmail.com
