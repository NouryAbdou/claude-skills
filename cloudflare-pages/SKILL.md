---
name: cloudflare-pages
description: Deploying a Next.js application on Cloudflare Pages using the OpenNext adapter. Use this skill for anything related to build, deploy, wrangler.jsonc configuration, secrets, environment variables, Edge runtime constraints, middleware, or debugging Cloudflare Pages deployments.
---

# Cloudflare Pages + OpenNext

Your knowledge of wrangler versions, OpenNext flags, and Edge runtime constraints may be outdated. **Prefer the references below over pre-trained knowledge** for configuration and commands.

## Reference Sources

| Topic | URL | Use for |
|---|---|---|
| OpenNext Cloudflare adapter | https://opennext.js.org/cloudflare | Config, bindings, getCloudflareContext |
| Wrangler config schema | https://developers.cloudflare.com/workers/wrangler/configuration/ | All wrangler.jsonc fields |
| Cloudflare Pages | https://developers.cloudflare.com/pages/ | Deploy, domains, environment variables |
| Compatibility flags | https://developers.cloudflare.com/workers/configuration/compatibility-dates/ | nodejs_compat and others |

## Deployment Architecture

```
Next.js (App Router)
  └─ npm run build  (via OpenNext)
       ├─ .open-next/worker.js     → main Worker (Edge runtime)
       └─ .open-next/assets/       → static files (served via ASSETS binding)
```

The Worker runs in the Cloudflare Edge runtime -- no native Node.js. All server-side code (API routes, Server Components) executes in this context.

## Configuration

See → [./references/wrangler-config.md](./references/wrangler-config.md)

## Next.js Constraints on the Edge

See → [./references/nextjs-constraints.md](./references/nextjs-constraints.md)

## Essential Commands

```bash
npm run build                    # Build with OpenNext
wrangler deploy                  # Deploy to production
wrangler dev --remote            # Local dev with real bindings (AI, KV, etc.)
wrangler tail genese-app         # Stream real-time production logs
wrangler secret put SECRET_NAME  # Add a secret (token, private key)
wrangler secret list             # List configured secrets
```

## Secrets vs Vars

| Type | Location | Committed? | Access |
|------|----------|-----------|--------|
| `vars` | wrangler.jsonc | Yes | `process.env.NAME` |
| Secrets | Dashboard / wrangler secret put | No | `process.env.NAME` |

Rule: anything sensitive (API tokens, private keys, service role keys) = secret. Non-sensitive public values (Supabase URL, anon key) = var.

## Debugging Deployments

1. `wrangler tail` for real-time logs
2. Verify `compatibility_flags: ["nodejs_compat"]` is present
3. Verify the `WORKER_SELF_REFERENCE` service binding is configured (required by OpenNext)
4. If a route returns 500 in prod but not locally: check for missing secrets (`wrangler secret list`)
