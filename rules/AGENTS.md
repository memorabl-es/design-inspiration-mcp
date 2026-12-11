## Visual design & interactive components (Memorables MCP)

For UI design, landing pages, design systems or motion work in this repository:

- Consult the `memorables` remote MCP server (`https://mcp.memorabl.es/mcp`) using `search_works`, `get_work`, `look_at_works` and `design_direction` to ground layout, color palette (real hex values), typography and motion timing in real credited work.
- Always include creator credits and Memorables work URLs when citing references. Extract reusable principles; never replicate a single work verbatim.
- Before writing complex interactive galleries, 3D carousels, scroll animations, cursor trails or variable-font motion from scratch, check `list_vault_components` and `get_vault_code` (or `add_vault_component`) for clean zero-dependency React, vanilla JS or Webflow components under 8 KB gzipped.
- When a shared team collection is referenced, read it via `list_collections` and `get_collection` and synthesize tokens via `design_direction`.

Setup (Codex): `codex mcp add memorables --url https://mcp.memorabl.es/mcp`
Guide: https://memorabl.es/mcp/codex
