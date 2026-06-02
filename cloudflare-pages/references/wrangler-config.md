# wrangler.jsonc -- Structure and Fields

## Full Template for Next.js + OpenNext

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "main": ".open-next/worker.js",
  "name": "your-app-name",
  "compatibility_date": "2026-06-01",       // use today's date at deploy time
  "compatibility_flags": ["nodejs_compat"], // REQUIRED for Next.js
  "assets": {
    "directory": ".open-next/assets",
    "binding": "ASSETS"                     // REQUIRED by OpenNext
  },
  "services": [
    {
      "binding": "WORKER_SELF_REFERENCE",   // REQUIRED by OpenNext
      "service": "your-app-name"            // must match "name" above
    }
  ],
  "observability": { "enabled": true },    // enables logs in the dashboard
  "vars": {
    "NEXT_PUBLIC_SUPABASE_URL": "https://...",
    "NEXT_PUBLIC_SUPABASE_ANON_KEY": "eyJ..."
  },
  // Optional bindings:
  "ai": { "binding": "AI" },               // Workers AI
  "kv_namespaces": [
    { "binding": "KV", "id": "xxx" }
  ],
  "d1_databases": [
    { "binding": "DB", "database_name": "mydb", "database_id": "xxx" }
  ]
}
```

## Required Fields for OpenNext

| Field | Value | Why |
|-------|-------|-----|
| `main` | `.open-next/worker.js` | Entry point of the compiled Worker |
| `assets.binding` | `"ASSETS"` | OpenNext serves static files through this binding |
| `services[].binding` | `"WORKER_SELF_REFERENCE"` | OpenNext calls itself for ISR/revalidation |
| `compatibility_flags` | `["nodejs_compat"]` | Enables Node.js APIs in the Edge runtime |

## Accessing Bindings in Code

Use `getCloudflareContext` from OpenNext to access bindings from Next.js routes:

```ts
import { getCloudflareContext } from "@opennextjs/cloudflare"

const { env } = await getCloudflareContext()
// env.AI, env.KV, env.DB, etc.
```
