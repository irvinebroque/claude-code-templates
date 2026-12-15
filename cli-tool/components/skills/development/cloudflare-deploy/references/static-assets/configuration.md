## Configuration

### Automatic Setup with `cf` (Recommended)

Run `cf init .` in a supported app so the [`cf` CLI](https://developers.cloudflare.com/cf/) automatically detects your framework and writes [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/):

```bash
npm install --global cf@latest
cf init .      # Configures supported Vite and framework projects
cf dev         # Local development
cf deploy      # Build and deploy
```

For static sites without a supported builder, use the site’s own build and preview commands, even after `cf init .`. Deploy the output directory directly (or use the generated deploy script):

```bash
cf deploy ./dist           # Replace ./dist with your output directory
cf previews deploy ./dist  # For a preview instead
```

### Customizing `cloudflare.config.ts`

Set `"type": "module"` in `package.json` and include `cf` in `devDependencies` (added automatically by `cf init .`). Note that `cloudflare.config.ts` does **not** have an `assets.directory` field—static assets come from Vite's client build (`@cloudflare/vite-plugin`), `assetsDirectory` in `wrangler.config.ts` for Wrangler builds, or positional `cf deploy ./dist`.

```typescript
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "my-worker",
    entrypoint,
    compatibilityDate: "2026-01-01",
    assets: {
      notFoundHandling: "single-page-application",
      htmlHandling: "auto-trailing-slash",
      runWorkerFirst: ["/api/*", "!/api/docs/*"],
    },
    env: {
      ASSETS: bindings.assets(),
    },
  },
});
```

For assets-only Vite/static projects, omit `entrypoint` and `env.ASSETS`:

```typescript
// cloudflare.config.ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-site",
    compatibilityDate: "2026-01-01",
    assets: {
      notFoundHandling: "single-page-application", // or "404-page" for static sites with 404.html
    },
  },
});
```

**Configuration keys (`worker.assets` in `cloudflare.config.ts` / `assets` in `wrangler.jsonc`):**

- `notFoundHandling` (`not_found_handling`): Behavior when asset not found
  - `"single-page-application"`: Serve `/index.html` for non-asset paths (default for SPAs)
  - `"404-page"`: Serve `/404.html` if present, otherwise 404
  - `"none"`: Return 404 for missing assets
- `htmlHandling` (`html_handling`): URL trailing slash behavior
- `runWorkerFirst` (`run_worker_first`): `boolean | string[]` — routes that invoke Worker before checking assets
- `ASSETS: bindings.assets()` (`assets.binding` in Wrangler): Access assets in Worker code via `env.ASSETS.fetch(request)`

### Existing Wrangler Projects (`wrangler.jsonc`)

For projects that already use `wrangler.jsonc`:

```jsonc
{
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-01-01",
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS",
    "not_found_handling": "single-page-application",
    "html_handling": "auto-trailing-slash",
    "run_worker_first": ["/api/*", "!/api/docs/*"]
  }
}
```

### not_found_handling Modes

| Mode | Behavior | Use Case |
|------|----------|----------|
| `"single-page-application"` | Serve `/index.html` for non-asset requests | React, Vue, Angular SPAs |
| `"404-page"` | Serve `/404.html` if exists, else 404 | Static sites with custom error page |
| `"none"` | Return 404 for missing assets | API-first or custom routing |

### html_handling Modes

Controls trailing slash behavior for HTML files:

| Mode | `/page` | `/page/` | Use Case |
|------|---------|----------|----------|
| `"auto-trailing-slash"` | Redirect to `/page/` if `/page/index.html` exists | Serve `/page/index.html` | Default, SEO-friendly |
| `"force-trailing-slash"` | Always redirect to `/page/` | Serve if exists | Consistent trailing slashes |
| `"drop-trailing-slash"` | Serve if exists | Redirect to `/page` | Cleaner URLs |
| `"none"` | No modification | No modification | Custom routing logic |

**Default:** `"auto-trailing-slash"`

### run_worker_first Configuration

Controls which requests invoke Worker before checking assets.

**Boolean syntax:**

```jsonc
{
  "assets": {
    "run_worker_first": true  // ALL requests invoke Worker
  }
}
```

**Array syntax (recommended):**

```jsonc
{
  "assets": {
    "run_worker_first": [
      "/api/*",           // Positive pattern: match API routes
      "/admin/*",         // Match admin routes
      "!/admin/assets/*"  // Negative pattern: exclude admin assets
    ]
  }
}
```

**Pattern rules:**

- Glob patterns: `*` (any chars), `**` (any path segments)
- Negative patterns: Prefix with `!` to exclude
- Precedence: Negative patterns override positive patterns
- Default: `false` (assets served directly)

**Decision guidance:**

- Use `true` for API-first apps (few static assets)
- Use array patterns for hybrid apps (APIs + static assets)
- Use `false` for static-first sites (minimal dynamic routes)

### .assetsignore File

Exclude files from upload using `.assetsignore` (same syntax as `.gitignore`):

```
# .assetsignore
_worker.js
*.map
*.md
node_modules/
.git/
```

**Common patterns:**

- `_worker.js` - Exclude Worker code from assets
- `*.map` - Exclude source maps
- `*.md` - Exclude markdown files
- Development artifacts

### Vite Plugin Integration

For Vite-based projects, `cf init .` installs `@cloudflare/vite-plugin` and adds `cloudflare()` to `vite.config.ts`. The plugin reads `cloudflare.config.ts` and bundles Vite's client build output as static assets automatically:

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import { cloudflare } from "@cloudflare/vite-plugin";

export default defineConfig({
  plugins: [cloudflare()],
});
```

**Features:**

- Automatic asset detection and serving during `cf dev`
- Hot module replacement for client assets and Worker code
- Production Build Output written to `.cloudflare/output/v1/` on `cf build` / `cf deploy`

### Key Compatibility Dates

| Date | Feature | Impact |
|------|---------|--------|
| `2025-04-01` | Navigation request optimization | SPAs skip Worker for navigation, reducing costs |

Use current date for new projects. See [Compatibility Dates](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) for full list.

### Mode-Specific Configuration

Use function-form `defineConfig(({ mode }) => ...)` in `cloudflare.config.ts` for staging vs production:

```typescript
// cloudflare.config.ts
import { defineConfig } from "cf/config";

export default defineConfig(({ mode }) => ({
  worker: {
    name: mode === "staging" ? "my-worker-staging" : "my-worker",
    compatibilityDate: "2026-01-01",
    assets: {
      notFoundHandling: mode === "staging" ? "404-page" : "single-page-application",
    },
  },
}));
```

Deploy with: `cf deploy --mode staging` (or `wrangler deploy --env staging` for existing `wrangler.jsonc` projects).
