# Mint Design System — Claude Instructions

## Auto-update rule: LAST_UPDATED

**Before every `git push` to this repo, update the `LAST_UPDATED` constant in `index.html` to the current date AND time.**

The constant is on this line:
```js
const LAST_UPDATED = 'YYYY-MM-DDTHH:MM';
```

Steps:
1. Get today's date + current time in `YYYY-MM-DDTHH:MM` format (24h)
2. Replace the value in `index.html`
3. Stage the change (`git add index.html`)
4. Include it in the commit before pushing

This ensures the "Updated DD/MM/YYYY · HH:MM" label in the header and sidebar always reflects the most recent deployment.

## Commit messages

**Never include a Co-Authored-By line in commit messages.** Keep commit messages concise and clean.

## Project info

- **Repo:** github.com/SagnikBagchi23/mint-design-system
- **Live URL:** https://mint-design-system.vercel.app
- **Server:** runs locally at http://localhost:3333 (`python3 -m http.server 3333` from the project dir)
- **Version:** v0.10 — bump `VERSION` constant in `index.html` for new releases
- **Git email:** sagnikbagchi2301@gmail.com
