## Design inspiration & interactive components (Memorables MCP)

Setup (Codex): `codex mcp add memorables --url https://mcp.memorabl.es/mcp`
Guide: https://memorabl.es/mcp/codex
Memorables Pro and Team include every tool, prompt and resource, including the components' code (`get_vault_code`), whether billed monthly or yearly. Pro billed monthly opens 10 components a month: ask the person before opening one that would count.

For UI design, landing pages, design systems or motion work in this repository:

- Consult the `memorables` remote MCP server (`https://mcp.memorabl.es/mcp`) using `search_works`, `get_work`, `look_at_works` and `design_direction` to ground layout, color palette (real hex values), typography and motion timing in real credited work. `get_topic` returns a topic's works exactly as its page on memorabl.es shows them.
- Always include creator credits and Memorables work URLs when citing references. Extract reusable principles; never replicate a single work verbatim.
- Before writing complex interactive galleries, 3D carousels, scroll animations, cursor trails or variable-font motion from scratch, check `list_vault_components` and `get_vault_component` (each component's weight, platforms and settings), then `get_vault_code` (or `add_vault_component`) for clean React, vanilla JS or Webflow code with the settings written in.
- When a shared team collection is referenced, read it via `list_collections` and `get_collection` and synthesize tokens via `design_direction`.
