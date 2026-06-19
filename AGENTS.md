This is an EmDash site -- a CMS built on Astro with a full admin UI. This is a
**blank** starting point (Cloudflare variant): EmDash is wired up with D1 + R2,
a single welcome page, and no demo content. Build the site up from here.

## Commands

```bash
bun x emdash dev      # Start dev server (runs migrations, generates types)
bun x emdash types    # Regenerate TypeScript types from schema
```

The admin UI is at `http://localhost:4321/_emdash/admin`.

## Key Files

| File                 | Purpose                                                           |
| -------------------- | ----------------------------------------------------------------- |
| `astro.config.mjs`   | Astro config with `emdash()` integration, D1 database, R2 storage |
| `wrangler.jsonc`     | Cloudflare deploy config (Worker name, `DB`/`MEDIA` bindings)     |
| `src/worker.ts`      | Cloudflare Worker entrypoint (boilerplate -- don't modify)        |
| `src/live.config.ts` | EmDash loader registration (boilerplate -- don't modify)          |
| `emdash-env.d.ts`    | Generated types for collections (auto-regenerated on dev start)   |
| `src/pages/`         | Astro pages -- all server-rendered                                |

## Skills

Agent skills are in `.agents/skills/`. Load them when working on specific tasks:

- **building-emdash-site** -- Querying content, rendering Portable Text, schema design, seed files, site features (menus, widgets, search, SEO, comments, bylines). Start here.
- **creating-plugins** -- Building EmDash plugins with hooks, storage, admin UI, API routes, and Portable Text block types.
- **emdash-cli** -- CLI commands for content management, seeding, type generation, and visual editing flow.

## Documentation

The EmDash docs are available as an MCP server at `https://docs.emdashcms.com/mcp`. When you need to verify an API, hook, config option, field type, or pattern, call `search_docs` against the live documentation rather than relying on training-data recall. The docs reflect current behaviour; assumptions may not.

This template ships with `.mcp.json`, `.cursor/mcp.json`, and `.vscode/mcp.json` so Claude Code, Cursor, and VS Code auto-discover the docs server.

## Rules

- All content pages must be server-rendered (`output: "server"`). No `getStaticPaths()` for CMS content.
- Image fields are objects (`{ src, alt }`), not strings. Use `<Image image={...} />` from `"emdash/ui"`.
- `entry.id` is the slug (for URLs). `entry.data.id` is the database ULID (for API calls like `getEntryTerms`).
- Always call `Astro.cache.set(cacheHint)` on pages that query content.
- Taxonomy names in queries must match the seed's `"name"` field exactly (e.g., `"category"` not `"categories"`).

## Stack

See `STACK.md` -- the toolchain (bun + Astro + EmDash + eslint + prettier) is fixed.
Do not swap the package manager, framework, or Cloudflare bindings (`DB`/`MEDIA`).
