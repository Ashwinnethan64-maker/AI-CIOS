# AI-CIOS — Project Rainfall

[![CI](https://github.com/Ashwinnethan64-maker/AI-CIOS/actions/workflows/ci.yml/badge.svg)](https://github.com/Ashwinnethan64-maker/AI-CIOS/actions/workflows/ci.yml)

**AI Crime Intelligence Operating System** — an open-source crime intelligence and investigation workspace built with React, TypeScript, Vite, and Zoho Catalyst serverless functions.

> [!NOTE]
> **Project Status:** Active development / prototype. All included reference records are synthetic demonstration data. Do not deploy this repository with real law-enforcement or personal data without completing the hardening steps listed in [SECURITY.md](SECURITY.md).

---

## Problem Statement

Investigators often work across fragmented FIR records, spreadsheets, map views, and disconnected intelligence notes. Linking repeat offenders, identifying geographic hotspots, and producing concise case summaries takes significant manual effort. AI-CIOS brings case management, GIS mapping, criminal network visualization, analytics, and an AI investigation assistant into a single unified web platform.

## Key Features

- **Case Explorer & Details** — Browse, filter, inspect, and submit synthetic FIR cases with entity tracking (victims, accused, evidence, applicable acts, and timelines).
- **Crime Map (GIS)** — Interactive Leaflet map with marker clustering, heatmap layers, filtering toolbar, and AI-assisted area analysis.
- **Criminal Network Graph** — Interactive relationship visualization powered by React Flow.
- **Analytics & Dashboard** — KPI summaries, predictive trends, and risk analysis built with Apache ECharts.
- **AI Investigator** — Chat-based investigation assistant integrated with Zoho QuickML and retrieval-augmented context over case data.
- **Reports** — PDF report generation via jsPDF (frontend) and PDFKit (backend).
- **Authentication** — Session handling via Zoho Catalyst, JWT cookies, and Google OAuth 2.0 SSO.

## Technology Stack

| Layer        | Technologies                                                                                             |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| **Frontend** | React 19, TypeScript 5.6, Vite 5, Tailwind CSS 3, React Router 6, TanStack React Query 5, React Hook Form, Zod |
| **UI & Viz** | ECharts (`echarts-for-react`), Leaflet (`react-leaflet`, `leaflet.heat`, `leaflet.markercluster`), React Flow, Framer Motion, Lucide Icons |
| **Backend**  | Node.js 24, Express 4, Zoho Catalyst Advanced I/O (`zcatalyst-sdk-node`), Zod 4, `jsonwebtoken`, `bcryptjs`, PDFKit |
| **AI / GIS** | Zoho QuickML connection (`quickml_connection`), MapTiler / OpenStreetMap tiles                           |
| **Platform** | Zoho Catalyst Web Client Hosting + Data Store + Serverless Functions                                     |
| **Tooling**  | ESLint 9, Prettier 3, GitHub Actions CI                                                                  |

---

## Architecture

```text
./
├── frontend/                   React + TypeScript + Vite application
│   ├── public/                 Brand logos, favicons, client-package.json
│   ├── src/
│   │   ├── components/         Shared UI components, guards, search, toasts
│   │   ├── layouts/            AppShell layout
│   │   ├── modules/            Domain modules (ai, analytics, cases, map, network)
│   │   ├── pages/              Route-level pages
│   │   ├── services/           Frontend API service helpers
│   │   ├── store/              AuthContext provider
│   │   └── utils/              API client & utility helpers
│   ├── .env.example            Frontend environment variable template
│   ├── package.json            Frontend dependencies & scripts
│   └── package-lock.json       Frontend lockfile
├── functions/
│   └── ai-cios/                Zoho Catalyst Advanced I/O Function (Node.js 24)
│       ├── index.js            Express application entry point
│       ├── ai/                 AI investigator chat routes (/ai/*)
│       ├── analytics/          Dashboard & risk analysis routes (/analytics/*)
│       ├── auth/               Login, logout, profile, Google SSO (/auth/*)
│       ├── cases/              FIR case CRUD routes (/cases/*)
│       ├── map/                Spatial analysis routes (/map/*)
│       ├── network/            Criminal network routes (/network/*)
│       ├── reports/            PDF report routes (/reports/*)
│       ├── settings/           Settings routes (/settings/*)
│       ├── system/             Health, search, alerts, audit logs, demo seeding (/system/*)
│       ├── middleware/         Auth, error handling, request validation
│       ├── services/           DB, cache, audit, QuickML, AI intelligence engine
│       ├── types/              Type definitions & Zod schemas
│       ├── data/               Synthetic dataset (10 FIRs, 14 officer profiles)
│       ├── catalyst-config.json Catalyst function runtime config (node24, advancedio)
│       ├── .env.example        Backend environment variable template
│       ├── package.json        Backend dependencies & scripts
│       └── package-lock.json   Backend lockfile
├── docs/                       Product design, architecture specs, progress tracker
├── .github/                    CI workflow, PR/issue templates, CODEOWNERS
├── catalyst.json               Catalyst hosting + function targets
└── project-template.zip        Catalyst Infrastructure as Code project template
```

---

## Cloud Configuration Setup

Before running the full authentication and database stack, configure Google Cloud and Zoho Catalyst.

### 1. Google Cloud Console Setup (SSO Credentials)

To enable the Google login flow:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project (e.g., `AI-CIOS Platform`).
3. Navigate to **APIs & Services** > **OAuth consent screen**:
   - Select **External** (or Internal within a Workspace organization) and click **Create**.
   - Fill in the app name, user support email, and developer contact, then save.
4. Navigate to **APIs & Services** > **Credentials**:
   - Click **+ Create Credentials** > **OAuth client ID** > **Web application**.
   - Under **Authorized JavaScript origins**, add:
     - `http://localhost:3000` (local Catalyst emulator)
     - `http://localhost:5173` (local Vite dev server)
     - _(Add your deployed Catalyst domain when hosting.)_
   - Under **Authorized redirect URIs**, add:
     - `http://localhost:3000/app/login`
     - `http://localhost:5173/app/login`
     - _(Add your deployed `/app/login` URI when hosting.)_
5. Copy the generated **Client ID** into `frontend/.env` as `VITE_GOOGLE_CLIENT_ID`.

### 2. Zoho Catalyst Console Setup (Database, Auth & CORS)

To import the datastore schema, constraints, and CORS configuration into a new project:

1. Open the [Zoho Catalyst Console](https://console.catalyst.zoho.com/).
2. Click the **Settings** icon in the top bar and select **Infrastructure as Code** under **General Settings**.
3. Click **Import New Project**, enter a project name, and upload **`project-template.zip`** from the repository root.
4. Click **Import** to provision the datastore tables and configuration.

### 3. Setting Up the QuickML Connection

The backend uses Zoho QuickML for AI model execution:

1. In the Catalyst Console sidebar under **Cloud Scale**, go to **Security & Identity** > **Connections**.
2. Click **Create Connection** and configure:
   - **Service Name:** `Catalyst by Zoho`
   - **Connection Name:** `quickml_connection`
   - **Scopes:** `QuickML.deployment.READ` (or the scope required by your deployment)
3. Click **Create and Connect**, then authorize the connection for your Zoho account.

---

## Local Development

### Prerequisites

- **Node.js 24**
- **Zoho Catalyst CLI:** `npm install -g zcatalyst-cli` (required for `catalyst serve` and deployment)

### Step 1: Link Your Catalyst Project

```bash
catalyst login
catalyst project:use
```

### Step 2: Configure Environment Variables

Copy the environment variable templates (never commit `.env` files):

```bash
cp frontend/.env.example frontend/.env
cp functions/ai-cios/.env.example functions/ai-cios/.env
```

Extract your IDs from the Catalyst Console URL:

```text
https://console.catalyst.zoho.in/baas/<Organization ID>/project/<Project ID>/Development#/...
```

#### Frontend (`frontend/.env`)

| Variable                 | Required | Description                        |
| ------------------------ | -------- | ---------------------------------- |
| `VITE_GOOGLE_CLIENT_ID`  | For SSO  | Google OAuth 2.0 Web Client ID     |
| `VITE_CATALYST_CLIENT_ID`| Yes      | Zoho Catalyst Organization ID (ZAID)|
| `VITE_MAPTILER_API_KEY`  | Optional | MapTiler API key for map tiles     |

#### Backend (`functions/ai-cios/.env`)

| Variable               | Required | Description                                                                 |
| ---------------------- | -------- | --------------------------------------------------------------------------- |
| `CATALYST_ORG_ID`      | Yes      | Zoho Catalyst Organization ID (ZAID)                                        |
| `CATALYST_PROJECT_ID`  | Yes      | Zoho Catalyst Project ID                                                    |
| `QUICKML_ACCESS_TOKEN` | Optional | Bearer token for local QuickML testing without a configured connection      |
| `JWT_SECRET`           | Recommended | Custom signing secret for JWT cookies (not yet in `.env.example`; set a strong value in any non-local environment) |

### Step 3: Install Dependencies

```bash
# Frontend
cd frontend
npm ci

# Backend
cd ../functions/ai-cios
npm ci

# Return to root
cd ../..
```

### Step 4: Start the Application

- **Full stack via Catalyst emulator:**
  ```bash
  catalyst serve
  ```
  - Web client: `http://localhost:3000/app/`
  - API base: `http://localhost:3000/server/ai-cios/`

- **Frontend dev server with HMR:**
  ```bash
  cd frontend && npm run dev
  ```
  - Web client: `http://localhost:5173/app/` (proxies API requests to `http://127.0.0.1:3000`)

### Step 5: Seed Synthetic Demo Data

With the Catalyst emulator running, seed the 10 synthetic Karnataka reference FIR cases:

```bash
curl -X POST http://localhost:3000/server/ai-cios/system/seed-demo-data
```

> [!NOTE]
> Seeding skips automatically if records already exist in the `firs` table.

---

## Testing & Verification

There is currently **no automated unit or end-to-end test suite** in this repository. Automated verification is provided by GitHub Actions CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) and can be run locally:

```bash
# Frontend lint, type-check, and production build
cd frontend
npm run lint
npm run build

# Backend JavaScript syntax validation
cd ../functions/ai-cios
find . -name '*.js' -not -path './node_modules/*' -print0 | xargs -0 -n1 node --check
```

`npm run build` runs `tsc -b` followed by `vite build`.

---

## API Endpoints

All endpoints are served under `/server/ai-cios/` in Catalyst and proxied via `/server/ai-cios` during local development.

| Method | Endpoint               | Description                              |
| ------ | ---------------------- | ---------------------------------------- |
| POST   | `/auth/login`          | Authenticate user (standard login)       |
| POST   | `/auth/logout`         | Logout user                              |
| GET    | `/auth/me`             | Get current authenticated session        |
| POST   | `/auth/google-login`   | Authenticate Google SSO & issue session  |
| GET    | `/cases`               | Get all FIR cases                        |
| GET    | `/cases/:firNumber`    | Get single FIR by number                 |
| GET    | `/analytics/dashboard` | Get KPI dashboard data                   |
| POST   | `/ai/chat`             | Query the AI investigation assistant     |
| POST   | `/map/analyze`         | Area analysis for map incidents          |
| GET    | `/network/explanation` | Criminal network AI explanation          |
| POST   | `/reports/pdf`         | Generate PDF report                      |
| GET    | `/system/health`       | Service health check                     |

---

## Catalyst Deployment

```bash
cd frontend
npm run build
cd ..
catalyst deploy
```

This deploys the `ai-cios` Advanced I/O function (`node24`) and hosts `frontend/dist/`. Automatic production deployments are intentionally not configured in CI.

---

## Roadmap & Documentation

- [Sprint Progress Tracker](docs/Progress-Tracker.md)
- [Phase 5 Development Roadmap](docs/AI-CIOS-Phase-5-Development-Roadmap.md)
- [Phase 4 System Architecture & Technical Blueprint](docs/AI-CIOS-Phase-4-System-Architecture-and-Technical-Blueprint.md)
- [Phase 6 AI & Intelligence Layer](docs/AI-CIOS-Phase-6-AI-and-Intelligence-Layer.md)
- [Phase 7 Testing, Optimization & Submission Prep](docs/AI-CIOS-Phase-7-Testing-Optimization-and-Submission-Preparation.md)

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, branch naming, validation checks, and the pull request process. Track notable updates in [CHANGELOG.md](CHANGELOG.md).

## Security

Please report security vulnerabilities responsibly as described in [SECURITY.md](SECURITY.md). Do not open public issues for suspected vulnerabilities.

## License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Ashwin Nethan.
