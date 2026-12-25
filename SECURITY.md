# Security Policy

AI-CIOS — Project Rainfall handles authentication, session management, synthetic law-enforcement case records, and AI-assisted analysis. Please help keep the project and its users safe by reporting vulnerabilities responsibly.

## Supported Versions

No formal tagged releases have been published yet. Security fixes are applied directly to the `main` branch.

| Branch / Version | Supported |
| ---------------- | --------- |
| `main`           | Yes       |

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security vulnerabilities.**

Instead, report suspected vulnerabilities privately using one of the following:

1. **GitHub Security Advisories** (preferred if enabled on the repository):  
   https://github.com/Ashwinnethan64-maker/AI-CIOS/security/advisories/new
2. **Direct contact with the maintainer:**  
   Ashwin Nethan — `ashwinnethan07@gmail.com`

When reporting, please include:

- A clear description of the vulnerability and its potential impact.
- Affected files, routes, or components (e.g., `functions/ai-cios/middleware/auth.js`).
- Steps to reproduce or a minimal proof of concept.
- Any suggested remediation, if you have one.

### Response Expectations

This is an open-source, maintainer-run project without a dedicated security team or SLA. Efforts will be made to acknowledge reports promptly, validate the issue, and coordinate a fix before public disclosure.

## Known Security Considerations (Prototype / Pre-Production)

AI-CIOS is currently in active development and **has not undergone a formal security audit**. Do **not** deploy it with real sensitive or law-enforcement data without addressing the following:

- **Environment & secret management:** Never commit `.env` files, API keys, JWT secrets, or tokens. Rotate any credentials that may have been exposed in git history.
- **Session & JWT hardening:** `functions/ai-cios/middleware/auth.js` currently requires explicit production configuration (`JWT_SECRET` and `NODE_ENV=production`) and contains legacy development fallbacks that must be hardened before production use.
- **Unprotected utility routes:** Certain routes under `/system/*` (such as `/system/seed-demo-data` and `/system/audit-logs`) are currently mounted without authentication middleware for local demo convenience.
- **Role-based access control:** Administrative mutations under `/auth/officers` should enforce role checks before production deployment.
- **Synthetic data only:** Only synthetic reference data should be used in development and public deployments.
