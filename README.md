<div align="center">
  <img src="public/scanova-logo.svg" width="96" height="96" alt="Scanova logo">
  <h1>Scanova Event Registration</h1>
  <p><strong>Thoughtful registration. Effortless entry.</strong></p>
  <p>Scanova gives attendees a QR ticket when they reserve a seat and helps organizers manage events, send confirmations, and check guests in.</p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-10182D?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js">
    <img src="https://img.shields.io/badge/React-34445F?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React">
    <img src="https://img.shields.io/badge/TypeScript-34445F?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript">
    <img src="https://img.shields.io/badge/Tailwind_CSS-34445F?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS">
    <img src="https://img.shields.io/badge/Supabase-10182D?style=flat-square&amp;logo=supabase&amp;logoColor=white" alt="Supabase">
    <img src="https://img.shields.io/badge/n8n-A74237?style=flat-square&amp;logo=n8n&amp;logoColor=white" alt="n8n">
    <img src="https://img.shields.io/badge/Gmail_API-A74237?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail API">
  </p>
  <p>
    <a href="#about">About</a> ·
    <a href="#project-showcase">Project Showcase</a> ·
    <a href="#highlights">Highlights</a> ·
    <a href="#features">Features</a> ·
    <a href="#tech-stack">Tech Stack</a> ·
    <a href="#team--contributors">Team / Contributors</a> ·
    <a href="#getting-started">Getting Started</a> ·
    <a href="#configuration">Configuration</a> ·
    <a href="#available-scripts">Available Scripts</a> ·
    <a href="#testing">Testing</a> ·
    <a href="#project-structure">Project Structure</a> ·
    <a href="#documentation">Documentation</a>
  </p>
</div>

## About

Scanova is an event registration and attendance system for seminars, workshops, and community events. Attendees can reserve a seat without creating an account. Organizers track registrations and check-ins in one place, replacing separate sign-up forms, attendee spreadsheets, and manual attendance lists.

Supabase PostgreSQL stores the operational records. After a reservation succeeds, Scanova issues a private QR ticket immediately and queues a confirmation for n8n to send through Gmail. On event day, organizers use the same ticket to verify entry.

[Open the live Scanova site](https://scanova-eventregistration.figma.site/)

## Project Showcase

See how attendees register and receive an automated Gmail confirmation, and how organizers manage events and verify QR tickets at check-in. Select any graphic to open it at full size.

<p align="center">
  <a href="output/linkedin/01-Scanova-Registration.png"><img src="output/linkedin/01-Scanova-Registration.png" width="360" alt="Attendee registration with event selection and seat availability"></a>
  <a href="output/linkedin/02-Scanova-Gmail-Confirmation.png"><img src="output/linkedin/02-Scanova-Gmail-Confirmation.png" width="360" alt="Sample automated Gmail confirmation with a centered QR ticket"></a>
</p>

<p align="center">
  <a href="output/linkedin/03-Scanova-Organizer-Dashboard.png"><img src="output/linkedin/03-Scanova-Organizer-Dashboard.png" width="360" alt="Organizer dashboard with event controls, attendance metrics, and CSV export"></a>
  <a href="output/linkedin/04-Scanova-QR-Check-In.png"><img src="output/linkedin/04-Scanova-QR-Check-In.png" width="360" alt="QR check-in showing a successful scan and an already checked-in ticket"></a>
</p>

## Highlights

- **Capacity protection** — PostgreSQL locks the event during registration to prevent concurrent requests from overselling the last seat. Idempotent request IDs let the browser retry safely.
- **Immediate QR tickets** — The registration page displays a scannable ticket even while the confirmation email is pending.
- **QR in the email body** — The confirmation draws the QR directly in the message and includes a PNG attachment as a fallback.
- **Flexible check-in** — Use a device camera, upload a saved QR image, or search for a ticket manually. A repeated scan returns the original check-in instead of recording another arrival.

## Features

### Attendees

- Browse the event catalog, check seat availability, and register for an open event.
- View and download a private QR ticket, add the event to a calendar, and preview the confirmation email.
- Receive the confirmation at the email address entered on the registration form when delivery is configured.

### Organizers

- Sign in with Supabase Auth and select an event for check-in. The underlying organizer role is `staff`.
- Scan a QR with a camera, upload a PNG, JPEG, or WebP, or look up an attendee by name, email, or ticket ID.
- See whether a ticket is valid, revoked, for another event, or already checked in.

### Administrators

- Create an event in a modal, edit event details and capacity, close registration, or archive an event to hide it from the catalog.
- Delete an archived event and its associated operational records after confirming the action.
- Search and filter the Attendee List, view attendance trends and delivery status, and export matching rows to CSV.
- Revoke tickets and requeue a confirmation after a definitive email-provider rejection.

### System features

- Supabase enforces duplicate-registration and check-in constraints. The database stores a digest of the QR reference.
- Scanova checks roles server-side, keeps organizer sessions in HTTP-only cookies, and records privileged actions in an audit log.
- n8n uses short-lived delivery claims and a send reservation to prevent duplicate provider sends. Scanova holds uncertain sends for review.
- Payload CMS provides a separate Figma-managed `/admin` for editorial content and media. Its Events collection is separate from Scanova’s operational events.

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4 |
| Backend and APIs | Next.js route handlers, Node.js, optional Supabase Edge Function relay |
| Database | Supabase PostgreSQL, `pg`, SQL migrations |
| Authentication | Supabase Auth and `@supabase/ssr` for Organizer access, Figma-managed Payload authentication for CMS editors |
| CMS and media | Payload CMS 4 beta, `@payloadcms/figma`, managed Media uploads |
| QR tickets | `qrcode` for PNGs and QR modules, ZXing for camera and image decoding |
| Automation and email | n8n, Gmail API with OAuth 2.0 |
| Testing | Node.js assertions, Fetch, PostgreSQL, and ZXing in the registration verifier |
| Tooling and deployment | mise, pnpm, oxfmt, Figma Make |

## Team / Contributors

| Name | Role | Contributions |
| --- | --- | --- |
| Czercie Lhyanne Basco | Full-Stack Developer | UI/UX mock-up, frontend and backend development, system integration |
| Jan Darwin Eugenio | QA Lead | Test planning, test case development, system testing, bug tracking and quality assurance |
| Mark Janel Cortas | Database Administrator | Database design, schema management, SQL queries, data integrity and database optimization |
| Geena Mae Nuesca | Frontend Developer | UI implementation, reusable frontend components, responsive layouts and interface refinement |
| Khyle Cervantes | Documentation & Integration | Technical documentation, system documentation, integration support and documentation maintenance |

## Getting Started

### Prerequisites

- Node.js `24.22.3` and pnpm `10.34.3`, as pinned in [`.mise.toml`](.mise.toml).
- A Supabase project and a Supabase Auth user for Organizer access.
- A connected Figma Make workspace for the managed Payload runtime. Use HTTPS for the deployed site and camera access. Localhost can be used for local camera testing.
- An n8n instance and a Gmail sender mailbox if you want confirmations delivered by email.

### Install and configure

Run the following from the repository root:

```bash
pnpm install --frozen-lockfile
```

Copy [`.env.example`](.env.example) to `.env`.

```bash
cp .env.example .env
```

```powershell
Copy-Item .env.example .env
```

1. Configure the database connection, Supabase Auth, application origin, and ticket signing key. See [Configuration](#configuration).
2. Apply the [Supabase migrations](supabase/migrations) in filename order using your project's migration tooling. Inspect the target schema before applying them to an existing database. Follow the [Supabase setup guide](SUPABASE_SETUP.md) to provision the schema and assign a `staff` or `admin` profile to an Auth user.
3. For email delivery, import the [n8n workflow](n8n/scanova-registration-confirmation.json), configure the matching header secret and Gmail OAuth credential, then publish the workflow and use its production webhook URL. See the [n8n setup guide](n8n/N8N_SETUP.md).
4. In Figma Make, use its managed preview. In a development environment with the required Figma context, run:

   ```bash
   pnpm dev
   ```

Use `http://localhost:3000` by default for local development. The Make preview uses the URL assigned to the workspace. The [Make lifecycle guide](.figma/README.md) documents the managed setup.

### Application entry points

| Route | Purpose |
| --- | --- |
| `/` | Public landing page and access to registration |
| `/events` | Public event catalog |
| `/?event=<uuid>` | Registration form with a specific event selected |
| `/?staff=events` | Organizer sign-in and role-appropriate event operations |
| `/?staff=scanner` | Organizer QR check-in |
| `/admin` | Figma-managed Payload CMS |
| `/api/scanova/*` | Public, Organizer, administrator, and automation endpoints |

## Configuration

The [environment template](.env.example) lists the common settings. Supply values for the features you enable.

| Variable | Default | Purpose |
| --- | --- | --- |
| `APP_URL` | `http://localhost:3000` in the template | Application origin for browser mutation checks. Use the published HTTPS origin in production. |
| `SUPABASE_URL` | Unset | Supabase project URL for Organizer authentication and the HTTPS relay. |
| `SUPABASE_PUBLISHABLE_KEY` | Unset | Supabase publishable key for Organizer authentication. |
| `SCANOVA_TICKET_KEY` | Unset | Required server-only signing key of at least 32 bytes. Keep it stable so existing QR tickets remain valid. |
| `DB_HOST`, `DB_USERNAME`, `DB_PASSWORD` | Unset | Direct PostgreSQL connection settings when `SUPABASE_DB_URL` is unset. |
| `DB_PORT` | `5432` | Port for a direct PostgreSQL connection. |
| `DB_DATABASE` | `postgres` in the template | Database name for a direct connection. |
| `SUPABASE_DB_URL` | Unset | Full connection-string alternative to individual database settings. |
| `SUPABASE_CA_FILE`, `SUPABASE_CA_CERT` | Unset | File path or PEM contents for the trusted CA used by the individual-settings PostgreSQL connection. |
| `N8N_WEBHOOK_URL` | Unset | Production webhook URL. Without it, registrations still issue QR tickets and email remains pending. |
| `N8N_WEBHOOK_SECRET` | Unset | Shared secret used in the `x-scanova-secret` header for delivery and automation callbacks. |
| `SCANOVA_EDGE_ENABLED` | Unset | Set to `true` to forward Scanova API requests to the Supabase Edge Function. |
| `SCANOVA_TEST_ORIGIN` | `http://localhost:3000` | Loopback origin used by the integration verifier. |

<details>
<summary>Managed runtime and relay settings</summary>

The HTTPS relay reads `SUPABASE_URL` and `SCANOVA_TICKET_KEY` on the server. The Edge Function uses its Supabase database connection and reads the application origin, authentication, ticket, and webhook settings from Supabase Vault. Shared signing and automation secrets must match across the runtimes that use them.

The direct authentication implementation accepts `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` as compatibility fallbacks. Keep database credentials, the ticket key, and the webhook secret in server-side configuration. Figma supplies its managed runtime and Payload settings.

</details>

## Available Scripts

| Script | Description |
| --- | --- |
| `pnpm dev` | Start the Next.js development server. Use Make’s existing preview in a managed workspace. |
| `pnpm build` | Run the integrated production build through `payload build`. |
| `pnpm start` | Serve a completed production build. |
| `pnpm format <path>` | Format the selected files with oxfmt. |
| `pnpm payload <command>` | Run a Payload CLI command in a configured workspace. |
| `pnpm generate:importmap` | Regenerate the Payload admin import map when recovering a missing or stale map. |
| `pnpm generate:types` | Run the configured Payload type-generation command. Make normally regenerates types automatically. |
| `pnpm exec tsc --noEmit --incremental false` | Check TypeScript without emitting build output. |
| `node --env-file=.env scripts/verify-registration.mjs` | Run the isolated registration integration verifier. |
| `node scripts/package-scanova-edge.mjs` | Package the Scanova Edge Function and its dependencies for deployment. |
| `node --env-file=.env scripts/configure-scanova-edge.mjs <host> <user> <site> <webhook>` | Store the relay’s runtime settings in Supabase Vault. |
| `figma make verify-deploy` | Verify the production build and inspect its route table in the Make lifecycle context. |

Figma Make invokes [`.figma/make/deploy`](.figma/make/deploy) and [`.figma/make/deploy-preview`](.figma/make/deploy-preview) for managed publishing and deployment previews.

## Testing

The repository includes a standalone integration verifier and manual acceptance checks.

```bash
pnpm exec tsc --noEmit --incremental false
node --env-file=.env scripts/verify-registration.mjs
```

Run the verifier against a running loopback preview and an isolated test database. Use individual `DB_*` connection settings and leave `N8N_WEBHOOK_URL` unset in both the app and test environments. The verifier creates fixtures, checks registration validation, duplicate and retry behavior, concurrent capacity, QR decoding, and persisted delivery records, then removes its fixtures. Setting `N8N_WEBHOOK_SECRET` also enables simulated delivery callback checks.

For manual acceptance, test Organizer permissions, camera and image upload, manual ticket lookup, and duplicate check-in. For email, use a staging event and an inbox you control to inspect the confirmation and verify the recorded delivery outcome.

## Project Structure

```text
.
├── .figma/make/                  # Managed install, preview, build, and deployment
├── n8n/                          # Gmail confirmation workflow and setup guide
├── public/                       # Static assets, including the Scanova logo
├── scripts/                      # Registration verification and edge deployment helpers
├── src/
│   ├── app/
│   │   ├── (frontend)/           # Public pages, Organizer UI, and Scanova API route
│   │   └── (payload)/            # Managed Payload CMS and API routes
│   ├── collections/             # Payload collection definitions
│   ├── lib/scanova/              # Auth, database, QR, delivery, and operation logic
│   └── payload.config.ts         # Figma-managed Payload configuration
├── supabase/
│   ├── functions/scanova-api/    # Supabase HTTPS relay entry point
│   └── migrations/              # Operational schema and delivery migrations
├── .env.example                  # Server environment template
├── API_DOCUMENTATION.md
└── SUPABASE_SETUP.md
```

## Documentation

| Resource | Covers |
| --- | --- |
| [Scanova API](API_DOCUMENTATION.md) | Request formats, route permissions, and check-in behavior |
| [Supabase setup](SUPABASE_SETUP.md) | Database connections, migrations, Organizer profiles, and retention |
| [n8n confirmation workflow](n8n/N8N_SETUP.md) | Gmail credentials, webhook setup, retries, and acceptance checks |
| [Figma Make lifecycle](.figma/README.md) | Project setup, preview, and publishing |
| [Registration verifier](scripts/verify-registration.mjs) | Integration assertions and temporary fixture cleanup |

<hr>

<div align="center">
  <sub>Scanova · Made for better arrivals.</sub>
</div>
