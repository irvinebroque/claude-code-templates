# C3 (create-cloudflare)

CLI for scaffolding Cloudflare Workers and Pages projects with framework templates, TypeScript, and deployment setup. For new Workers or configuring an existing project with [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), you can also start directly with the [`cf` CLI](https://developers.cloudflare.com/cf/) (`cf init my-worker` or `cf init .`).

## Quick Start

```bash
# New Worker or auto-configure an existing app with cf CLI
cf init my-worker
cf init .

# Interactive C3 scaffold
npm create cloudflare@latest my-app

# Worker (API/WebSocket/Cron)
npm create cloudflare@latest my-api -- --type=hello-world --ts

# Web framework on Workers (default — includes Static Assets & Workers Builds)
npm create cloudflare@latest my-site -- --framework=astro
npm create cloudflare@latest my-next-app -- --framework=next   # Configures vinext on Workers

# Cloudflare Pages (explicit --platform=pages)
npm create cloudflare@latest my-pages-site -- --type=web-app --framework=astro --platform=pages
```

## Platform Decision Tree

```
What are you building?

├─ API / WebSocket / Cron / Email handler
│   └─ Workers (default) — `cf init my-api` or `npm create cloudflare@latest my-api -- --type=hello-world`
│
├─ Static site / SPA / SSG / Full-stack app (Vite, Astro, SvelteKit, React Router, Nuxt, Next.js via vinext)
│   └─ Workers (default — Static Assets + Git-connected Workers Builds & Preview URLs)
│       cf init .  (existing app)  |  npm create cloudflare@latest my-app -- --framework=<name>
│
├─ Existing project without Cloudflare config
│   └─ cf init .  (auto-detects framework/assets and writes cloudflare.config.ts)
│
└─ Targeting Cloudflare Pages specifically
    └─ Add --platform=pages
        npm create cloudflare@latest my-site -- --type=web-app --framework=astro --platform=pages
```

**Note:** C3 defaults to Workers for both APIs and web frameworks. Pass `--platform=pages` only when targeting Cloudflare Pages specifically.

## Interactive Flow

When run without flags, C3 prompts in this order:

1. **Project name** - Directory to create (defaults to current dir with `.`)
2. **Application type** - `hello-world`, `web-app`, `demo`, `pre-existing`, `remote-template`
3. **Platform** - `workers` (default) or `pages` (for web apps only)
4. **Framework** - If web-app: `next`, `remix`, `astro`, `react-router`, `solid`, `svelte`, etc.
5. **TypeScript** - `yes` (recommended) or `no`
6. **Git** - Initialize repository? `yes` or `no`
7. **Deploy** - Deploy now? `yes` or `no` (requires `wrangler login`)

## Installation Methods

```bash
# NPM
npm create cloudflare@latest

# Yarn
yarn create cloudflare

# PNPM
pnpm create cloudflare@latest
```

## In This Reference

| File | Purpose | Use When |
|------|---------|----------|
| **api.md** | Complete CLI flag reference | Scripting, CI/CD, advanced usage |
| **configuration.md** | Generated files, bindings, types | Understanding output, customization |
| **patterns.md** | Workflows, CI/CD, monorepos | Real-world integration |
| **gotchas.md** | Troubleshooting failures | Deployment blocked, errors |

## Reading Order

| Task | Read |
|------|------|
| Create first project | README only |
| Set up CI/CD | README → api → patterns |
| Debug failed deploy | gotchas |
| Understand generated files | configuration |
| Full CLI reference | api |
| Create custom template | patterns → configuration |
| Convert existing project | README → patterns |

## Post-Creation

```bash
cd my-app

# Local dev with hot reload
npm run dev

# Generate TypeScript types for bindings
npm run cf-typegen

# Deploy to Cloudflare
npm run deploy
```

## See Also

- **workers/README.md** - Workers runtime, bindings, APIs
- **workers-ai/README.md** - AI/ML models
- **pages/README.md** - Pages-specific features
- **wrangler/README.md** - Wrangler CLI beyond initial setup
- **d1/README.md** - SQLite database
- **r2/README.md** - Object storage
