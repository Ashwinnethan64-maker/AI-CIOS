## Summary

<!-- Briefly describe what this PR changes and why. -->

## Area Affected

- [ ] Frontend (`frontend/`)
- [ ] Backend / Catalyst Function (`functions/ai-cios/`)
- [ ] Documentation (`README.md`, `docs/`, etc.)
- [ ] CI / Repository Config (`.github/`, `catalyst.json`, etc.)

## Related Issue

<!-- Link any related issue, e.g., Fixes #12 -->

## Verification Performed

<!-- Describe the checks and manual tests you actually ran. Do not claim tests you did not run. -->

- [ ] `cd frontend && npm run lint`
- [ ] `cd frontend && npm run build` (runs `tsc -b && vite build`)
- [ ] Backend syntax check (`node --check` on modified `.js` files in `functions/ai-cios/`)
- [ ] Manual verification against `catalyst serve` or standalone `npm run dev` (if API/auth/UI behavior changed)

## Screenshots / Recordings

<!-- Add before/after screenshots for UI changes. Remove if not applicable. -->

## Security & Data Checklist

- [ ] No `.env` files, API keys, tokens, or secrets are included.
- [ ] Any sample data added is strictly synthetic (no real personal or law-enforcement data).
- [ ] Auth, validation, and security headers were not weakened.
