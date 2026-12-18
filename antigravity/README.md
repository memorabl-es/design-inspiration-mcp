# Memorables for Antigravity

Memorables is a hand-picked archive of memorable design on the internet: websites, interfaces, motion, 3D, experimental work, branding, typography, illustration and product design. Every piece is credited to the people who made it and linked to where it was first shared.

This plugin brings the archive and the Memorables Vault into Antigravity:

- **Find real references.** Search by what a work shows, by creator or studio, by tool (Three.js, GSAP, Rive, Blender, SwiftUI), by topic or by color and real hex palette.
- **Turn them into a direction.** `design_direction` reads a few works or a collection and returns their shared grammar, a hex palette, how each looks and moves, and the creators to credit.
- **Organize moodboards.** Read, create and fill personal and shared team collections from the agent.
- **Use Vault web components.** Browse 3D galleries, carousels, scroll effects and type in motion, then get clean React, vanilla JavaScript or Webflow code with your settings written in.

## What's inside

| Component | Path |
| --- | --- |
| MCP server `memorables` (remote, Streamable HTTP, OAuth 2.0) | `mcp_config.json` |
| Skill `memorables-design-inspiration` | `skills/memorables-design-inspiration/SKILL.md` |

## Sign-in and access

The first time a tool runs, Antigravity opens Memorables in your browser: sign in, then choose **Connect**. There is no API key to paste. The tools are included with a Memorables **Pro** or **Team** plan; plans are described at https://memorabl.es/pricing.

## Use the server without the plugin

Add it to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "memorables": {
      "serverUrl": "https://mcp.memorabl.es/mcp"
    }
  }
}
```

## Links

- Documentation: https://memorabl.es/mcp
- Source and agent rules: https://github.com/memorabl-es/design-inspiration-mcp
- Support: hey@memorabl.es
