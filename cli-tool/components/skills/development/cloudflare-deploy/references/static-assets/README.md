# Cloudflare Static Assets Skill Reference

Expert guidance for deploying and configuring static assets with Cloudflare Workers. This skill covers automatic configuration with the [`cf` CLI](https://developers.cloudflare.com/cf/), [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) patterns, routing architectures, asset binding usage, and best practices for static sites, SPAs, SSGs, and full-stack applications.

## Quick Start

**Framework or Vite app (automatic configuration):**

```bash
npm install --global cf@latest
cf init .        # Configures supported frameworks and generates cloudflare.config.ts
cf dev           # Local development server
cf deploy        # Build and deploy
```

**Pre-built static site / SSG (Hugo, Zola, MkDocs, Eleventy, static exports):**

```bash
# Run your build tool first (e.g. npm run build / hugo / zola build / mkdocs build)
cf deploy ./dist           # Replace ./dist with your actual output directory
cf previews deploy ./dist  # For a preview instead
```

**Git-connected deploys & PR previews:** Connect the repository via [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) or run `cf previews deploy` for a supported app (`cf previews deploy ./dist` for prebuilt assets).

**Optional Worker + `ASSETS` binding** (for API routes, auth, or custom headers alongside static files):

```typescript
// src/index.ts
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const url = new URL(request.url);
    if (url.pathname.startsWith("/api/")) {
      return Response.json({ status: "ok" });
    }
    return env.ASSETS.fetch(request);
  },
};
```

## Workers Static Assets vs Cloudflare Pages

| Factor | Workers Static Assets | Cloudflare Pages |
|--------|----------------------|------------------|
| **Use case** | Static sites, SPAs, SSGs, full-stack frameworks, hybrid API + frontend apps | Existing Pages projects, static sites with `/functions` routing |
| **Git CI/CD & previews** | [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) & `cf previews deploy` | Built-in Pages Git integration & branch previews |
| **Worker control** | Full Workers runtime, bindings (D1, KV, R2, DO, Queues, Workflows), `runWorkerFirst` | Pages Functions (`/functions`) or `_worker.js` |
| **Configuration** | `cf init .` + `cloudflare.config.ts` (or `cf deploy ./dist`) | Dashboard build settings / `wrangler.jsonc` |
| **Frameworks** | Vite, React, Vue, Astro, SvelteKit, React Router, TanStack Start, Nuxt, Next.js ([vinext](https://vinext.dev/)) | Framework adapters targeting Pages |

**Decision tree:**

- New static site, SSG, or SPA? → Workers Static Assets (`cf init .` / `cf deploy ./dist`)
- API routes + SPA or custom routing logic? → Workers Static Assets
- Full-stack framework (Vite, Astro, SvelteKit, React Router, Nuxt, Next.js via `vinext`)? → Workers Static Assets
- Maintaining an existing Pages project? → Cloudflare Pages (`../pages/`)

## Reading Order

1. **configuration.md** - `cf init .`, `cloudflare.config.ts` (and `wrangler.jsonc`) options, routing patterns
2. **api.md** - ASSETS binding API, request/response handling
3. **patterns.md** - Common patterns (SPA, API routes, auth, A/B testing)
4. **gotchas.md** - Limits, errors, performance tips

## In This Reference

- **[configuration.md](configuration.md)** - Setup, deployment, configuration
- **[api.md](api.md)** - API endpoints, methods, interfaces
- **[patterns.md](patterns.md)** - Common patterns, use cases, examples
- **[gotchas.md](gotchas.md)** - Troubleshooting, best practices, limitations

## See Also

- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Static Assets Docs](https://developers.cloudflare.com/workers/static-assets/)
- [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/)
- [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- [Cloudflare Pages](https://developers.cloudflare.com/pages/)
