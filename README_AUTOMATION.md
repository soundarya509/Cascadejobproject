Automation setup

This repository contains a small automation setup that includes:

- Husky pre-commit hook (runs lint-staged)
- lint-staged config (runs Prettier on staged frontend/backend files)
- A code generator script to scaffold a new backend route: `scripts/generate-route.js`

Setup

1. Install root dev dependencies:
   cd <repo-root>
   npm install

2. Activate Husky hooks:
   npm run prepare

3. Configure project-specific lint commands by editing `package.json` -> `scripts.lint` if needed.

Generate a new backend route (example)

  node scripts/generate-route.js notifications

This will:
- Create `backend/src/routes/notifications.ts` with a basic Router
- Update `backend/src/index.ts` to import and register the route at `/api/notifications`

Notes

- The generator edits `backend/src/index.ts` automatically, but double-check the changes and test the dev server.
- If you prefer Husky to be set up differently, run `npx husky install` and then add hooks manually.
