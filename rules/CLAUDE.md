## Design references & interactive components (Memorables MCP)

When designing a new page, hero section, landing layout, art direction system or interactive component:

1. **Ground visual decisions in real work first.** Call the `memorables` MCP server (`search_works`, `get_work`, `look_at_works`, `design_direction`) to anchor layout rhythm, typography, real hex palettes and motion principles in handpicked references instead of defaulting to generic layouts.
2. **Always credit creators.** Whenever presenting design references from Memorables, name the designer or studio and include the Memorables work link. Study principles—never clone a single work.
3. **Use Vault components before hand-coding complex motion.** For 3D galleries, curved carousels, parallax grids, cursor image trails or kinetic typography, check `list_vault_components` and `get_vault_component`, then fetch tuned zero-dependency code via `get_vault_code` (or the `add_vault_component` prompt) in React, vanilla JS or Webflow.
4. **Reuse team moodboards.** If the user mentions a personal or shared team collection, call `list_collections`, `get_collection` and `design_direction` to translate the saved references directly into CSS tokens and UI rules.

Setup: `claude mcp add --transport http memorables https://mcp.memorabl.es/mcp`
Guide: https://memorabl.es/mcp/claude-code
