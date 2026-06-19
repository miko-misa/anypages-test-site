# EmDash Blank Template (Cloudflare)

A blank [EmDash](https://github.com/emdash-cms/emdash) site, deployed on Cloudflare
Workers with D1 and R2. EmDash is wired up with a single welcome page and no demo
content -- a clean starting point to build from.

This is anypages' canonical starter: vendored from the official `blog-cloudflare`
template and reduced to a blank state. See `STACK.md` for the fixed stack and what
was changed.

## What's Included

- EmDash CMS + admin UI (`/_emdash/admin`)
- Cloudflare wiring: `@astrojs/cloudflare`, D1 (`DB`), R2 (`MEDIA`)
- A single welcome page at `/`
- Fixed toolchain: bun + Astro + EmDash + eslint + prettier

## Infrastructure

- **Runtime:** Cloudflare Workers
- **Database:** D1
- **Storage:** R2
- **Framework:** Astro with `@astrojs/cloudflare`

## Local Development

```bash
bun install
bun run dev
```

## Deploying

```bash
bun run deploy
```

Wrangler provisions D1 and R2 on first deploy if they don't already exist.

## See Also

- [EmDash documentation](https://github.com/emdash-cms/emdash/tree/main/docs)
- EmDash docs MCP server: `https://docs.emdashcms.com/mcp`
