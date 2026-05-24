# netlify-to-createos — Migration Skill Plan

## Overview

A fully implemented NodeOps CreateOS Skill that migrates Netlify sites to CreateOS.
Parses `netlify.toml`, maps build settings, environment variables, redirects,
headers, and functions, then orchestrates the CreateOS MCP API to deploy.

## Status

**Implemented** — SKILL.md is production-ready. See the file for the full migration skill.

## Directory Structure

```
netlify-to-createos/
├── PLAN.md                          # This file
├── SKILL.md                         # Main skill definition (core deliverable)
├── config/
│   └── config.json                  # Netlify→CreateOS mapping, runtime table
├── references/
│   ├── netlify-toml-reference.md    # Documented netlify.toml schema for the agent
│   └── migration-patterns.md        # Common patterns (redirects, functions, forms)
└── scripts/
    ├── parse-netlify-config.sh      # Bash helper to extract settings from netlify.toml
    └── migrate-env.sh               # Helper to export Netlify env vars
```

## SKILL.md — Planned Sections

### Frontmatter

```yaml
name: netlify-to-createos
description: "Migrate web apps from Netlify to CreateOS. Parses netlify.toml, maps
  build settings, environment variables, redirects, headers, functions, and deploys
  to CreateOS. Activate when user mentions: migrating from Netlify, leaving Netlify,
  moving off Netlify, netlify.toml, Netlify alternatives, replacing Netlify..."
```

### Body Sections

1. **When to use this skill** — trigger phrases, exclusion criteria
2. **Prerequisites** — CreateOS account, MCP/API key, Netlify admin access
3. **Netlify → CreateOS concept mapping table:**
   - `[build]` → CreateOS project settings
   - `[build.environment]` → CreateProjectEnvironment vars
   - `[[redirects]]` → app-level routing (guided manual step)
   - `[[headers]]` → guided manual step (not yet automated)
   - `[functions]` → CreateOS (separate project or container)
   - `[edge_functions]` → not supported, alternatives
   - `[[plugins]]` → manual review per plugin
   - Forms / Identity / Split Testing → incompatible, alternative guidance
4. **Migration workflow** (8 steps):
   - Step 1: Inventory (read netlify.toml, package.json, produce summary)
   - Step 2: Flag incompatibilities (feature mapping table)
   - Step 3: Create CreateOS project (MCP calls: `CheckProjectUniqueName` → `CreateProject` Pattern A → `CreateProjectEnvironment`)
   - Step 4: Migrate environment variables (map `NETLIFY_*` vars)
   - Step 5: Handle Netlify-specific code (scan, flag, don't rewrite)
   - Step 6: Trigger deployment (`TriggerLatestDeployment`, poll `GetDeployment`)
   - Step 7: Domain handoff (guide via `CreateDomain` MCP tool)
   - Step 8: Post-migration checklist
5. **Feature compatibility table** — full matrix (build, env, redirects, headers, functions, edge, background, plugins, forms, identity, split testing, deploy previews, branch deploy)
6. **Failure modes & rollback** — keep Netlify active, `DeleteProject` to rollback
7. **What this skill does NOT do** — auto-rewrite functions, migrate edge functions, migrate form submissions
8. **Resources** — links to docs

## Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Target platform | Netlify | Clearest config file (netlify.toml), largest migration audience |
| Project creation default | Pattern A (Build AI) | Mirrors vercel-to-createos recommendation |
| MCP mode | Preferred | Auth handled by MCP server, no API key needed |
| Complicated cases | Concierge fallback | Route to mailto:business@nodeops.xyz |
| Config format | JSON | Matches existing createos skill conventions |
| Script language | Bash | Zero dependencies, works in any agent's bash tool |

## Future Expansion (Memory)

The same architecture can be cloned for other reserved stubs:

| Platform | Config File | Key Differences |
|----------|-------------|-----------------|
| **flyio-to-createos** | `fly.toml` | Docker-focused, volumes, WireGuard |
| **heroku-to-createos** | `Procfile` + `app.json` | Dyno types, add-ons, Heroku Postgres |
| **render-to-createos** | `render.yaml` | Blueprint, services, cron jobs |

Each follows the same 8-step workflow pattern with platform-specific:
- Config parsing logic
- Feature mapping table
- Environment variable renames
- Code pattern detection

## Implementation Order

1. `config/config.json` — mapping tables, runtime support
2. `SKILL.md` sections 1-4 (when to use, prerequisites, concept mapping, workflow)
3. `SKILL.md` sections 5-8 (compatibility, failure modes, exclusions, resources)
4. `references/netlify-toml-reference.md`
5. `references/migration-patterns.md`
6. `scripts/parse-netlify-config.sh`
7. `scripts/migrate-env.sh`
