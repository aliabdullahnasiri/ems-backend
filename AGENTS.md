<!-- prowl-agent -->
## Prowl project context

This repo has a Prowl index of its files, symbols, and how they connect. For any
semantic or structural question -- where code is, what it does, who calls it, or
what a change touches -- **run the read-only prowl CLI first**; do not grep or
read whole files just to locate things. Prowl reindexes what changed before each
query, so answers stay current and are cited to file:line, returned in one call
instead of a grep hit list you then open files to disambiguate.

| Question | First command |
|---|---|
| Map the repository | `prowl overview` |
| Locate a feature or concept | `prowl search "<question>"` |
| Locate a named symbol | `prowl find <name>` |
| Read one symbol's source | `prowl def <name-or-id>` |
| Inspect a file's structure | `prowl outline <path>` |
| Trace who uses a symbol | `prowl references <name-or-id>` |
| Size a change's blast radius | `prowl impact <path>` |
| Inspect uncommitted work | `prowl wip` / `prowl changed` |
| Read a located line range | `prowl peek <file:start-end>` |

Keep grep for exact literal or regex text and glob for filename patterns. CLI
output is token-lean TOON by default; add --format human|toon|json|markdown. If
your harness also wires Prowl as an MCP server, the same index is reachable
there; the CLI needs no server and is the first choice.
<!-- /prowl-agent -->

<!-- prowl-agent:map -->
## Prowl project map

Auto-generated from the Prowl index, refreshed on each `overview`/`init`. Prefer retrieving from Prowl (and reading the cited files) over grepping or relying on training memory; this is the current shape of the repo.

- size: 308 files, 1679 symbols, 1836 edges (resolved 1104, external deps 732, unresolved 0)
- languages: python:289 markdown:15 ini:1 json:1 toml:1 yaml:1
- subsystems: src/app(205,python) · tests/api(19,python) · tests/services(19,python) · tests/models(16,python) · tests/schemas(8,python)
- entrypoints: src/app/api/routers/auth/sessions.py · src/app/api/routers/hawalas.py · src/app/__init__.py · src/app/api/routers/organizations.py · src/app/api/routers/roles.py · src/app/api/routers/auth/passwords.py · src/app/api/routers/exchanges.py · src/app/api/routers/auth/verification.py · (+27 more)
- central files (most depended-on): src/app/core/i18n/types.py · src/app/core/config.py · src/app/core/i18n/translator.py · src/app/core/settings.py · src/app/schemas/base/model.py
- read these guides first: README.md

Depth on demand: `prowl find|def|outline|references <name>`, `search <text>`, `context search "<question>"`, `sketch <ui>`.
<!-- /prowl-agent:map -->
