# Migration Plan: larkskill.app Domain

## Target Architecture

```
larkskill.app                  -> Cloudflare Pages (Portal + Landing)
docs.larkskill.app             -> Mintlify (CNAME)
mcp.larkskill.app              -> Cloudflare Worker (proxy to Supabase)
mcp.larkskill.app/oauth/callback -> OAuth callback
```

## Phases

| Phase | Description | Owner | Status |
|-------|------------|-------|--------|
| 1 | DNS + Infra setup | User (manual) | Pending |
| 2 | MCP Worker proxy | Claude Code | Pending |
| 3 | Mintlify custom domain | User (manual) | Pending |
| 4 | Portal custom domain | User (manual) | Pending |
| 5 | Backend CORS + OAuth fix | Claude Code (portal project) | Pending |
| 6 | Update docs URLs | Claude Code (this project) | Pending |
| 7 | Lark App redirect URI | User (manual) | Pending |
| 8 | Verify + cleanup | Both | Pending |

## Phase Details

- [Phase 1: DNS Setup](./phase-01-dns-setup.md)
- [Phase 2: MCP Worker Proxy](./phase-02-mcp-worker-proxy.md)
- [Phase 3: Mintlify Custom Domain](./phase-03-mintlify-custom-domain.md)
- [Phase 4: Portal Custom Domain](./phase-04-portal-custom-domain.md)
- [Phase 5: Backend CORS + OAuth](./phase-05-backend-cors-oauth.md)
- [Phase 6: Update Docs URLs](./phase-06-update-docs-urls.md)
- [Phase 7: Lark App Redirect URI](./phase-07-lark-redirect-uri.md)
- [Phase 8: Verify + Cleanup](./phase-08-verify-cleanup.md)

## Dependencies

```
Phase 1 (DNS) -> Phase 2 (Worker), Phase 3 (Mintlify), Phase 4 (Pages)
Phase 2 (Worker) -> Phase 5 (CORS)
Phase 4 (Pages) -> Phase 5 (CORS)
Phase 5 (CORS) -> Phase 6 (Docs), Phase 7 (Lark Redirect)
Phase 6 + 7 -> Phase 8 (Verify)
```

## Rollback

Old URLs (`larkskill.pages.dev`, Supabase direct) keep working throughout migration.
Only Phase 7 (Lark redirect URI) is non-reversible - old callback URL stops working.
If issues: revert Lark redirect URI to Supabase URL.

## CORS Bug Found

Server currently returns `Access-Control-Allow-Origin: https://larkskills.pages.dev` (plural "skills")
but portal is at `https://larkskill.pages.dev` (singular). Fix in Phase 5.
