# Contributing to AI-CIOS (Project Rainfall)

Thank you for your interest in contributing to **AI-CIOS — Project Rainfall**. This guide covers local setup, repository conventions, validation checks, and the pull request workflow for both the frontend (`frontend/`) and the Zoho Catalyst serverless backend (`functions/ai-cios/`).

## Prerequisites

- **Node.js 24** (matches `functions/ai-cios/catalyst-config.json` stack `node24`)
- **npm** (bundled with Node.js)
- **Git**
- **Zoho Catalyst CLI** (`npm install -g zcatalyst-cli`) — optional if you are only working on frontend UI/build checks, required to run the full local emulator (`catalyst serve`).

## Local Setup

1. Fork and clone the repository:

   ```bash
   git clone https://github.com/Ashwinnethan64-maker/AI-CIOS.git
   cd AI-CIOS
   ```

2. Create local environment files from the templates (never commit `.env` files):

   ```bash
   cp frontend/.env.example frontend/.env
   cp functions/ai-cios/.env.example functions/ai-cios/.env
   ```

3. Install dependencies with lockfiles:

   ```bash
   cd frontend && npm ci
   cd ../functions/ai-cios && npm ci
   cd ../..
   ```

4. Run locally:

   - **Frontend dev server (HMR):**
     ```bash
     cd frontend && npm run dev
     ```
     Serves the app at `http://localhost:5173/app/`.
   - **Backend standalone (no Catalyst emulator):**
     ```bash
     cd functions/ai-cios && npm run dev
     ```
   - **Full Catalyst emulator (frontend + backend):**
     ```bash
     catalyst serve
     ```
     Serves the client at `http://localhost:3000/app/` and the API at `http://localhost:3000/server/ai-cios/`.

## Repository Layout

- `frontend/` — React 19 + TypeScript + Vite application (Tailwind CSS, React Query, Leaflet, ECharts, React Flow, jsPDF).
- `functions/ai-cios/` — Zoho Catalyst Advanced I/O Express API (Node.js 24) with routers for `auth`, `cases`, `analytics`, `ai`, `map`, `network`, `reports`, `settings`, and `system`.
- `docs/` — Product design, architecture blueprints, and sprint progress tracker.
- `project-template.zip` — Zoho Catalyst Infrastructure as Code project template.

## Branch Naming

Create a focused branch from `main`:

- `feat/<short-description>` — new features or modules
- `fix/<short-description>` — bug fixes
- `docs/<short-description>` — documentation updates
- `ci/<short-description>` — CI/workflow changes
- `refactor/<short-description>` — code improvements without behavior change
- `security/<short-description>` — security hardening

## Commit Messages

Use clear, concise commit messages describing **what** changed and **why**. Conventional prefixes (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `ci:`, `security:`) are encouraged.

- Keep commits small and focused on a single concern.
- Never commit `.env` files, API keys, tokens, or real law-enforcement / personal data. All sample data in `functions/ai-cios/data/` must remain synthetic.

## Validation & Testing

There is currently **no automated unit or end-to-end test suite** configured in this repository. Before opening a pull request, run the available checks that match CI:

### Frontend

```bash
cd frontend
npm run lint
npm run build
```

`npm run build` runs `tsc -b` (TypeScript type checking) followed by `vite build`.

### Backend (`functions/ai-cios`)

Validate JavaScript syntax for all backend source files:

```bash
cd functions/ai-cios
find . -name '*.js' -not -path './node_modules/*' -exec node --check {} +
```

If you modify API routes, middleware, or Catalyst Data Store queries, test them against `catalyst serve` or standalone `npm run dev` and note what you manually verified in your pull request description.

## Pull Request Process

1. Rebase or merge the latest `main` into your branch.
2. Ensure all CI checks in `.github/workflows/ci.yml` pass.
3. Fill out `.github/PULL_REQUEST_TEMPLATE.md`, including:
   - What changed and why.
   - Which area is affected (`frontend`, `functions/ai-cios`, `docs`, `ci`).
   - Exact validation steps executed (and manual checks for untested areas).
   - Screenshots for UI changes.
4. Keep PRs small enough to review clearly. Do not mix unrelated formatting or asset changes with functional fixes.

## Code Style

- Frontend uses ESLint (`frontend/eslint.config.js`) and Prettier (`frontend/.prettierrc.json`).
- Keep TypeScript `strict` mode clean; avoid introducing new `any` usages.
- Backend uses CommonJS (`require` / `module.exports`) to stay compatible with the Zoho Catalyst `node24` Advanced I/O runtime.
- Do not modify `frontend/public/Ai-cios_2.ico` or generated branding assets unless the PR specifically updates branding.

## Security & Sensitive Data

- Do not report security vulnerabilities in public issues. Follow [SECURITY.md](SECURITY.md).
- Never commit secrets, OAuth client secrets, QuickML tokens, or production database exports.

## License

By contributing to AI-CIOS, you agree that your contributions will be licensed under the [MIT License](LICENSE).
