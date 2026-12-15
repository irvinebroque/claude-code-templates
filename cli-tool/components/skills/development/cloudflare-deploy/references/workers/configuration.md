# Workers Configuration

## Automatic Configuration (Recommended)

Start with the [`cf` CLI](https://developers.cloudflare.com/cf/) so you do not have to hand-author configuration from scratch:

```bash
npm install --global cf@latest
cf init my-worker   # New project
cf init .           # Auto-configure an existing project
```

`cf init .` detects the framework or static output, installs `cf` (and `@cloudflare/vite-plugin` for Vite projects), adds a `deploy` script (while `cf init my-worker` scaffolds a full project with `dev`, `build`, and `deploy` scripts), and generates [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/). Set `"type": "module"` in `package.json` and use the latest patch of a supported Node.js LTS release (Bun is not supported for loading `cloudflare.config.ts`).

### Typed Configuration Example

Customize the generated `cloudflare.config.ts` when adding bindings, triggers, modes, or static asset routing:

```typescript
// cloudflare.config.ts
import { bindings, defineConfig, triggers } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode }) => {
  const isStaging = mode === "staging";
  return {
    worker: {
      name: isStaging ? "my-worker-staging" : "my-worker",
      entrypoint,
      compatibilityDate: "2026-01-01", // Use a current compatibility date
      compatibilityFlags: ["nodejs_compat"],
      observability: { enabled: true },
      assets: {
        notFoundHandling: "single-page-application",
        runWorkerFirst: ["/api/*"],
      },
      env: {
        ENVIRONMENT: bindings.text(isStaging ? "staging" : "production"),
        MY_KV: bindings.kv({ id: "<KV_NAMESPACE_ID>" }),
        MY_BUCKET: bindings.r2({ name: "my-bucket" }),
        DB: bindings.d1({ name: "my-db", id: "<D1_DATABASE_ID>" }),
        API_KEY: bindings.secret(),
      },
      triggers: [
        triggers.scheduled({ schedule: "0 */6 * * *" }),
      ],
    },
  };
});
```

- **Static assets**: `cloudflare.config.ts` does not have an `assets.directory` field; static assets come from Vite's client build (`@cloudflare/vite-plugin`), `assetsDirectory` in `wrangler.config.ts` for Wrangler builds, or positional `cf deploy ./dist`. Add `ASSETS: bindings.assets()` under `worker.env` to fetch assets from Worker code.
- **Types**: The Cloudflare Vite plugin updates `.cloudflare/types/index.d.ts` automatically; run `cf workers types` to regenerate manually, and include `".cloudflare/types"` and `"cloudflare.config.ts"` in `tsconfig.json`.
- **Modes**: Function-form `defineConfig(({ mode }) => ...)` returns a complete config per mode (no merging). Deploy with `cf deploy --mode staging`.
- **Secrets**: Upload with `cf deploy --secrets-file .env.production`, `cf workers secrets update API_KEY --worker my-worker` for an existing Worker, or `npx wrangler secret put API_KEY --name my-worker` for Wrangler projects.
- **CI/CD**: Run `npx cf build` followed by `npx cf deploy --prebuilt` with `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` ([`cf` in CI](https://developers.cloudflare.com/cf/ci/)).

---

## Existing Wrangler Projects (`wrangler.jsonc`)

If the repository already has `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml` (and no `cloudflare.config.ts`), keep using Wrangler commands—or convert to `cloudflare.config.ts` with `cf migrate` ([Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/)). Do not run `cf init .` or `cf deploy` directly in an unmigrated Wrangler project.

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-01-01", // Use current date for new projects
  
  // Bindings (non-inheritable)
  "vars": { "ENVIRONMENT": "production" },
  "kv_namespaces": [{ "binding": "MY_KV", "id": "abc123" }],
  "r2_buckets": [{ "binding": "MY_BUCKET", "bucket_name": "my-bucket" }],
  "d1_databases": [{ "binding": "DB", "database_name": "my-db", "database_id": "xyz789" }],
  
  // Environments
  "env": {
    "staging": {
      "vars": { "ENVIRONMENT": "staging" },
      "kv_namespaces": [{ "binding": "MY_KV", "id": "staging-id" }]
    }
  }
}
```

## Configuration Rules

**Inheritable**: `name`, `main`, `compatibility_date`, `routes`, `workers_dev`  
**Non-inheritable**: All bindings (`vars`, `kv_namespaces`, `r2_buckets`, etc.)  
**Top-level only**: `migrations`, `keep_vars`, `send_metrics`

**ALWAYS set `compatibility_date` to current date for new projects**

## Bindings

```jsonc
{
  // Environment variables - access via env.VAR_NAME
  "vars": { "ENVIRONMENT": "production" },
  
  // KV (key-value storage)
  "kv_namespaces": [{ "binding": "MY_KV", "id": "abc123" }],
  
  // R2 (object storage)
  "r2_buckets": [{ "binding": "MY_BUCKET", "bucket_name": "my-bucket" }],
  
  // D1 (SQL database)
  "d1_databases": [{ "binding": "DB", "database_name": "my-db", "database_id": "xyz789" }],
  
  // Durable Objects (stateful coordination)
  "durable_objects": {
    "bindings": [{ "name": "COUNTER", "class_name": "Counter" }]
  },
  
  // Queues (message queues)
  "queues": {
    "producers": [{ "binding": "MY_QUEUE", "queue": "my-queue" }],
    "consumers": [{ "queue": "my-queue", "max_batch_size": 10 }]
  },
  
  // Service bindings (worker-to-worker RPC)
  "services": [{ "binding": "SERVICE_B", "service": "service-b" }],
  
  // Analytics Engine
  "analytics_engine_datasets": [{ "binding": "ANALYTICS" }]
}
```

### Secrets

Set via CLI (never in config):

```bash
npx wrangler secret put API_KEY
```

Access: `env.API_KEY`

### Automatic Provisioning (Beta)

Bindings without IDs are auto-created:

```jsonc
{ "kv_namespaces": [{ "binding": "MY_KV" }] }  // ID added on deploy
```

## Routes & Triggers

```jsonc
{
  "routes": [
    { "pattern": "example.com/*", "zone_name": "example.com" }
  ],
  "triggers": {
    "crons": ["0 */6 * * *"]  // Every 6 hours
  }
}
```

## TypeScript Setup

### Automatic Type Generation (Recommended)

```bash
npx wrangler types  # Generates worker-configuration.d.ts for existing Wrangler projects
```

`tsconfig.json`:

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "types": ["./worker-configuration.d.ts"]
  },
  "include": ["src/**/*"]
}
```

Use the generated global `Env` type directly:

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    await env.MY_KV.get('key');  // Fully typed, autocomplete works
    return new Response('OK');
  },
};
```

Re-run `npx wrangler types` after changing bindings in wrangler.jsonc

### Manual Type Definition (Legacy)

```typescript
interface Env {
  MY_KV: KVNamespace;
  DB: D1Database;
  API_KEY: string;
}
```

## Advanced Options

```jsonc
{
  // Auto-locate compute near data sources
  "placement": { "mode": "smart" },
  
  // Enable Node.js built-ins (Buffer, process, path, etc.)
  "compatibility_flags": ["nodejs_compat_v2"],
  
  // Observability (10% sampling)
  "observability": { "enabled": true, "head_sampling_rate": 0.1 }
}
```

### Node.js Compatibility

`nodejs_compat_v2` enables:
- `Buffer`, `process.env`, `path`, `stream`
- CommonJS `require()` for Node modules
- `node:` imports (e.g., `import { Buffer } from 'node:buffer'`)

**Note:** Adds ~1-2ms cold start overhead. Use Workers APIs (R2, KV) when possible

## Deployment Commands

```bash
# cf CLI projects (cloudflare.config.ts)
cf deploy                         # Production
cf deploy --mode staging          # Named mode
cf deploy --dry-run               # Build and validate only
cf build && cf deploy --prebuilt  # CI prebuilt deploy
cf previews deploy                # Branch preview

# Existing Wrangler projects (wrangler.jsonc)
npx wrangler deploy               # Production
npx wrangler deploy --env staging
npx wrangler deploy --dry-run     # Validate only
```

## See Also

- [API](./api.md) - Runtime APIs and bindings usage
- [Patterns](./patterns.md) - Deployment strategies
- [Wrangler](../wrangler/README.md) - CLI reference
