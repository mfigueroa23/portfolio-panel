# Portfolio Panel
[![Release](https://github.com/mfigueroa23/portfolio-panel/actions/workflows/release.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-panel/actions/workflows/release.yaml)
[![Security](https://github.com/mfigueroa23/portfolio-panel/actions/workflows/security.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-panel/actions/workflows/security.yaml)
[![Version](https://img.shields.io/github/v/release/mfigueroa23/portfolio-panel)](https://github.com/mfigueroa23/portfolio-panel/releases/latest)
[![License: MIT](https://img.shields.io/github/license/mfigueroa23/portfolio-panel)](LICENSE)

Admin panel of [marco.figueroa-sanchez.com](https://marco.figueroa-sanchez.com), my personal portfolio. It lets me write, translate and publish everything on the site without touching code or releasing a new version.

**[Live panel](https://panel.figueroa-sanchez.com)** (owner access only) · **[Live site](https://marco.figueroa-sanchez.com)** · **[API repository](https://github.com/mfigueroa23/portfolio-api)** · **[Web repository](https://github.com/mfigueroa23/portfolio-web)**

![Sign-in page of the panel](docs/login.png)

## Features
- **Content management** for projects, experience, blog posts, certifications, testimonials and the home sections.
- **Drafts and publishing** for projects and posts.
- **Markdown editor** with a live preview identical to the site, including Mermaid diagrams.
- **English and Spanish** versions of every text, with a label on items that are not translated.
- **Testimonial review**: approve, edit or reject what visitors submit.
- **File library** for images and PDFs, and a resume for each language.

## Tech stack
| Area | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Server Actions), React 19, TypeScript |
| Styles | Tailwind CSS 4 |
| Sign-in | Google Identity Services |
| Testing | Vitest, Testing Library |
| Code quality | ESLint, SonarQube Cloud |
| Delivery | Vercel, with Docker and Kubernetes as the fallback |

## Architecture
```mermaid
flowchart LR
    visitor([Visitor]) --> web[Web<br/>Angular SSR]
    owner([Owner]) --> panel[Panel<br/>Next.js]
    web --> api[API<br/>NestJS]
    panel --> api
    web --> agent[AI assistant]
    panel -. sign-in .-> google[Google Identity]
    api --> db[(PostgreSQL)]
    api --> brevo[Brevo<br/>email]
    style panel stroke:#20b2a6,stroke-width:3px
```

| Path | Contents |
|---|---|
| `app` | Routes, layouts and the session Server Actions |
| `components` | Interface, grouped by feature |
| `lib` | API client, collection definitions, validation and helpers |
| `proxy.ts` | Redirects visitors without a session to the login |

### Technical decisions
- **Forms defined by data.** Each collection is described once in `lib/collections.ts`, and the same list and form components render all of them.
- **No secrets or database.** The API owns the data and checks every request. The panel only holds the session token, in memory and in an `httpOnly`, `SameSite=Strict` cookie that expires with it, never in Web Storage.
- **Preview rendered by the API.** The editor uses the same renderer as the site, so the preview always matches the published page.
- **Minimal image.** The container has no shell, BusyBox or npm, which leaves less to patch and less to attack.

## Getting started
You need Node.js 26, pnpm 12, a running [API](https://github.com/mfigueroa23/portfolio-api) and a Google OAuth client ID.

```bash
git clone https://github.com/mfigueroa23/portfolio-panel.git
cd portfolio-panel
pnpm install
cp .env.example .env.local   # then set your values
pnpm dev -p 3001             # http://localhost:3001, as the API uses 3000
```

| Variable | Description |
|---|---|
| `API_URL` | Base URL of the API. Production by default; use `http://localhost:3000` for a local one |
| `GOOGLE_CLIENT_ID` | OAuth web client ID. It is public and must match the API's `google_client_id` |

Both are fixed at build time. To sign in locally, add `http://localhost:3001` to the authorized origins of the Google OAuth client and to the API's `cors_origin` table.

## Commands
| Command | Description |
|---|---|
| `pnpm dev` | Run the development server |
| `pnpm build` | Build for production |
| `pnpm start` | Run the production build |
| `pnpm test` | Unit and component tests |
| `pnpm test:cov` | Tests with coverage |
| `pnpm lint` | Lint with ESLint |

## Testing and CI/CD
- **Testing**, on every pull request: lint, unit and component tests, and build.
- **Security**, on pull requests and daily: CodeQL, SonarQube Cloud, OSV-Scanner, Dependency Review and Docker Scout. Critical and high findings fail the build.
- **Release**, on every push to `main`: builds the `amd64` and `arm64` image, scans it, tags it with the `package.json` version and deploys it to the Kubernetes fallback by digest.
- **Vercel** deploys `main` to production.

The full setup, including Google sign-in and the DNS failover, is in [Deployment](docs/deployment.md).

## Security
Please report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Author
**Marco Figueroa**, software engineer and system administrator in Santiago, Chile.

[Website](https://marco.figueroa-sanchez.com) · [LinkedIn](https://www.linkedin.com/in/mfigueroa23) · [marco@figueroa-sanchez.com](mailto:marco@figueroa-sanchez.com)

## License
[MIT](LICENSE) © 2026 Marco Antonio Figueroa Sanchez
