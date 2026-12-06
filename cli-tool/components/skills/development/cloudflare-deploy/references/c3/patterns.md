# C3 Usage Patterns

## Quick Workflows

For new Workers or existing apps using [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), start with the [`cf` CLI](https://developers.cloudflare.com/cf/):

```bash
# New Worker or auto-configure an existing project with cf CLI
cf init my-api
cf init .

# TypeScript API Worker (C3)
npm create cloudflare@latest my-api -- --type=hello-world --lang=ts --deploy

# Next.js on Workers (configures vinext)
npm create cloudflare@latest my-app -- --framework=next

# Astro site on Workers (default)
npm create cloudflare@latest my-blog -- --type=web-app --framework=astro --ts

# Astro site on Cloudflare Pages (explicit --platform=pages)
npm create cloudflare@latest my-pages-blog -- --type=web-app --framework=astro --platform=pages --ts
```

## CI/CD (GitHub Actions)

```yaml
- name: Deploy
  run: npm run deploy
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

**Non-interactive requires:**
```bash
--type=<value>       # Required
--no-git             # Recommended (CI already in git)
--no-deploy          # Deploy separately with secrets
--framework=<value>  # For web-app
--ts / --no-ts       # Required
```

## Monorepo

C3 detects workspace config (`package.json` workspaces or `pnpm-workspace.yaml`).

```bash
cd packages/
npm create cloudflare@latest my-worker -- --type=hello-world --lang=ts --no-deploy
```

## Custom Templates

```bash
# GitHub repo
npm create cloudflare@latest -- --template=username/repo
npm create cloudflare@latest -- --template=cloudflare/templates/worker-openapi

# Local path
npm create cloudflare@latest my-app -- --template=../my-template
```

**Template requires `c3.config.json`:**
```json
{
  "name": "my-template",
  "category": "hello-world",
  "copies": [{ "path": "src/" }, { "path": "wrangler.jsonc" }],
  "transforms": [{ "path": "package.json", "jsonc": { "name": "{{projectName}}" }}]
}
```

## Existing Projects

Use [`cf init .`](https://developers.cloudflare.com/cf/get-started/first-worker/#start-from-an-existing-project) to auto-configure an existing app with [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) (or `npx vinext init` for existing Next.js apps):

```bash
# Auto-configure an existing Vite/framework or static app for Workers
cf init .

# Add vinext to an existing Next.js app for Workers
npx vinext check && npx vinext init

# Or import a pre-existing Worker script with C3
npm create cloudflare@latest . -- --type=pre-existing --existing-script=./dist/index.js
```

## Post-Creation Checklist

1. Review `wrangler.jsonc` - set `compatibility_date`, verify `name`
2. Create bindings: `wrangler kv namespace create`, `wrangler d1 create`, `wrangler r2 bucket create`
3. Generate types: `npm run cf-typegen`
4. Test: `npm run dev`
5. Deploy: `npm run deploy`
6. Set secrets: `wrangler secret put SECRET_NAME`
