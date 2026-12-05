# SplitSheet

**A clearer way to document music rights workflows.**

SplitSheet helps studios, producers, labels, and rights teams organize projects, record contributor splits, request acknowledgments, and maintain a working rights ledger—all in one operator-led workflow.

[Visit splitsheet.ca](https://splitsheet.ca) · [Project documentation](docs/README.md) · [Report a security issue](SECURITY.md)

> **Important:** SplitSheet is workflow and recordkeeping software, not a law firm or a source of legal advice. A record of acknowledgment is not, by itself, a guarantee that an agreement is enforceable. Have qualified entertainment counsel review agreements and workflows for your use case.

## At a glance

| | |
| --- | --- |
| **Product** | Music-project, split-confirmation, and rights-ledger workflows |
| **Users** | Operators and the contributors they invite |
| **Contributor access** | Public, tokenized confirmation link; no contributor account required |
| **Application** | React, TypeScript, Vite, and Express |
| **Data** | PostgreSQL, Neon, and Drizzle ORM |
| **Integrations** | Stripe billing; configurable operator authentication |
| **Deployment** | Vercel build and serverless API configuration |

## The workflow

1. **Set up a project.** An operator records the project, contributors, roles, and proposed ownership splits.
2. **Invite contributors.** SplitSheet creates a shareable confirmation link, which can also be presented as a QR code.
3. **Collect a response.** Contributors can review the details and confirm or request a change without creating an account.
4. **Keep a record.** The system stores the submitted response and supporting request metadata, associates it with the relevant legal-notice version, and makes project status available to the operator.
5. **Track rights over time.** Operators can use the rights ledger to maintain song and ownership records alongside project activity.

## What the platform supports

- **Project and contributor management** — organize music projects, collaborators, roles, and split details.
- **Accountless confirmation** — provide token-based public links for invited contributors.
- **Response evidence** — retain confirmation records and relevant request metadata for operational follow-up.
- **Versioned notices** — publish legal-document versions and associate the applicable version with a confirmation record.
- **Rights ledger** — keep asset and ownership history in an operator-managed workspace.
- **Billing and administration** — connect operator plans to Stripe and manage platform settings.

These features help teams keep their records organized; they do not determine ownership or replace an executed agreement.

## How it fits together

```text
Contributor / operator browser
              │
              ▼
      React + Vite application
              │  /api/*
              ▼
         Express API ─────── Stripe
              │
              ▼
       PostgreSQL (Neon)
```

The client and server share TypeScript types and database definitions. Drizzle ORM connects the application schema to PostgreSQL. In production, Vercel serves the built client and routes API traffic to the Express API bundle.

## Technology

| Area | Technologies |
| --- | --- |
| Client | React 18, TypeScript, Vite, Wouter, TanStack Query |
| UI | Radix UI, Tailwind CSS, shadcn-style components |
| API | Node.js, Express, TypeScript |
| Data | PostgreSQL, Neon serverless driver, Drizzle ORM |
| Authentication | Session-based authentication with configurable local, social, Auth0, and OIDC options |
| Payments | Stripe subscriptions and webhook processing |
| Hosting | Vercel |

## Get started locally

### Prerequisites

- Node.js 20 or later
- npm
- A PostgreSQL database (a dedicated Neon development database is also suitable)

### Install and configure

```bash
git clone https://github.com/Atlas965/split-sheet-platform.git
cd split-sheet-platform
npm install
```

Create a local environment file from the example:

```powershell
Copy-Item .env.example .env
```

On macOS or Linux, use `cp .env.example .env` instead. Set `DATABASE_URL` to a **development-only** database and replace `SESSION_SECRET` with a unique local value. The example configures local development authentication; configure Stripe keys only if you need to exercise billing features.

Apply the schema to your development database and start the application:

```bash
npm run db:push
npm run dev
```

The development server uses port `5000` by default. Keep `.env` and all real credentials out of version control. Do not point schema-push commands at a production database.

### Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local application |
| `npm run check` | Run the TypeScript compiler |
| `npm test` | Run the Vitest suite |
| `npm run build` | Build the client and server |
| `npm run build:vercel` | Build the Vercel client and API bundle |
| `npm run db:push` | Push the Drizzle schema to the configured database |

## Repository map

```text
client/       React application and contributor-facing pages
server/       Express API, authentication, billing, and workflows
shared/       Shared types and Drizzle schema
api/          Vercel API bundle
docs/         Development, API, and architecture references
scripts/      Development and operations utilities
```

## Documentation

| Guide | What it covers |
| --- | --- |
| [Documentation index](docs/README.md) | Available project guides |
| [Development setup](docs/DEVELOPMENT_SETUP.md) | Local tooling and development workflow |
| [API reference](docs/API_DOCUMENTATION.md) | API surfaces and request/response notes |
| [Authentication architecture](AUTHENTICATION_ARCHITECTURE.md) | Authentication design |
| [Security policy](SECURITY.md) | Security reporting and project guidance |
| [Component guide](docs/COMPONENT_GUIDE.md) | UI component conventions |
| [Vercel / Express notes](docs/VERCEL_EXPRESS_MIGRATION.md) | Deployment and integration notes |

## Deployment

The repository includes Vercel configuration. The production build command is:

```bash
npm run build:vercel
```

Configure database, session, authentication, and integration credentials in the hosting provider's environment settings. Use separate development, preview, and production credentials and databases. Configure Stripe webhook endpoints and secrets for the deployment environment in Stripe and the hosting dashboard; never commit them to the repository.

## Project references

The following primary documentation informed the stack and integration guidance in this README:

- [React — Learn React](https://react.dev/learn)
- [Vite — Getting Started](https://vite.dev/guide/)
- [Express — Installing](https://expressjs.com/en/starter/installing/)
- [Drizzle ORM — Overview](https://orm.drizzle.team/docs/overview)
- [Drizzle — Get started with Neon](https://orm.drizzle.team/docs/get-started/neon-new)
- [Stripe — Build a subscriptions integration](https://docs.stripe.com/billing/subscriptions/build-subscriptions)
- [Stripe — Webhooks](https://docs.stripe.com/webhooks)
- [Vercel — Node.js runtime](https://vercel.com/docs/functions/runtimes/node-js)

## Product and legal boundaries

SplitSheet is designed to help operators coordinate contributors and preserve an operational record of project information and responses. It is not a law firm, does not provide legal advice, and does not guarantee legal effect, ownership, or enforceability. Operators and contributors are responsible for the accuracy of submitted information and for obtaining appropriate legal advice.
