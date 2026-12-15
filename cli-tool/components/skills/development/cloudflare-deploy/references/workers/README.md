# Cloudflare Workers

Expert guidance for building, deploying, and optimizing Cloudflare Workers applications.

## Overview

Cloudflare Workers run on V8 isolates (NOT containers/VMs):
- Extremely fast cold starts (< 1ms)
- Global deployment across 300+ locations
- Web standards compliant (fetch, URL, Headers, Request, Response)
- Support JS/TS, Python, Rust, and WebAssembly

**Key principle**: Workers use web platform APIs wherever possible for portability.

## Module Worker Pattern (Recommended)

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    return new Response('Hello World!');
  },
};
```

**Handler parameters**:
- `request`: Incoming HTTP request (standard Request object)
- `env`: Environment bindings (KV, D1, R2, secrets, vars)
- `ctx`: Execution context (`waitUntil`, `passThroughOnException`)

## Essential Commands

Use the [`cf` CLI](https://developers.cloudflare.com/cf/) with [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) for new projects:

```bash
npm install --global cf@latest       # Install cf CLI (Node.js LTS; Bun unsupported)
cf init my-worker && cd my-worker    # Create a new Worker project
cf init .                            # OR: configure a supported existing app
cf dev                               # Local dev server
cf build                             # Build to .cloudflare/output/v1/
cf deploy                            # Build and deploy to production
cf deploy --mode staging             # Deploy a specific mode
cf deploy ./dist                     # Deploy a pre-built static output directory
cf previews deploy                   # Preview a supported app; use `cf previews deploy ./dist` for static output
cf workers types                     # Generate .cloudflare/types/index.d.ts
cf observability tail --worker NAME  # Stream logs (requires Workers Logs)
```

For existing projects that already use `wrangler.jsonc`/`wrangler.toml`:

```bash
npx wrangler dev                     # Local dev
npx wrangler deploy                  # Production
npx wrangler deploy --env staging    # Specific environment
npx wrangler tail                    # Stream logs
npx wrangler secret put API_KEY      # Set secret
```

## When to Use Workers

- Full-stack web applications (React, Vue, Astro, SvelteKit, React Router, TanStack Start, Nuxt, and Next.js via [vinext](https://vinext.dev/))
- Static sites and SPAs with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- Git-connected CI/CD and preview URLs with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- API endpoints at the edge
- Request/response transformation
- Authentication/authorization layers
- A/B testing and feature flags
- Rate limiting and security
- Proxy/routing logic
- WebSocket applications

## Quick Start

**New project:**
```bash
npm install --global cf@latest
cf init my-worker
cd my-worker
cf dev
cf deploy
```

**Existing app (automatic configuration):**
```bash
cf init .    # Configures a supported framework and writes cloudflare.config.ts
cf dev
cf deploy
```

## Handler Signatures

```typescript
// HTTP requests
async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response>

// Cron triggers
async scheduled(event: ScheduledEvent, env: Env, ctx: ExecutionContext): Promise<void>

// Queue consumer
async queue(batch: MessageBatch, env: Env, ctx: ExecutionContext): Promise<void>

// Tail consumer
async tail(events: TraceItem[], env: Env, ctx: ExecutionContext): Promise<void>
```

## Resources

**Docs**: https://developers.cloudflare.com/workers/  
**`cf` CLI**: https://developers.cloudflare.com/cf/  
**`cloudflare.config.ts`**: https://developers.cloudflare.com/cf/projects/cloudflare-config/  
**Workers Builds (Git CI/CD)**: https://developers.cloudflare.com/workers/ci-cd/builds/  
**Static Assets**: https://developers.cloudflare.com/workers/static-assets/  
**Examples**: https://developers.cloudflare.com/workers/examples/  
**Runtime APIs**: https://developers.cloudflare.com/workers/runtime-apis/

## In This Reference

- [Configuration](./configuration.md) - `cf init`, `cloudflare.config.ts` (and `wrangler.jsonc`), bindings, modes
- [API](./api.md) - Runtime APIs, bindings, execution context
- [Patterns](./patterns.md) - Common workflows, testing, optimization
- [Frameworks](./frameworks.md) - Full-stack frameworks (`vinext`, Vite, Astro, SvelteKit), Hono, routing
- [Gotchas](./gotchas.md) - Common issues, limits, troubleshooting

## Reading Order

| Task | Start With | Then Read |
|------|------------|-----------|
| First Worker | README → Configuration → API | Patterns |
| Add framework | Frameworks | Configuration (bindings) |
| Add storage/bindings | Configuration → API (binding usage) | See Also links |
| Debug issues | Gotchas | API (specific binding docs) |
| Production optimization | Patterns | API (caching, streaming) |
| Type safety | Configuration (TypeScript) | Frameworks (Hono typing) |

## See Also

- [KV](../kv/README.md) - Key-value storage
- [D1](../d1/README.md) - SQL database
- [R2](../r2/README.md) - Object storage
- [Durable Objects](../durable-objects/README.md) - Stateful coordination
- [Queues](../queues/README.md) - Message queues
- [Wrangler](../wrangler/README.md) - CLI tool reference
