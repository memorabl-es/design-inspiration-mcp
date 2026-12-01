# Design Inspiration MCP — Memorables

Memorables MCP is a remote design inspiration MCP server for Claude, Claude Code, Cursor, ChatGPT, Codex and other MCP clients. It reads the hand-picked works of [Memorables](https://memorabl.es) (web, interface, motion, 3D, experimental, branding, typography, illustration and product design), each credited to its creator, linked to its original post and tagged with 14 canonical colors and the real hex palette extracted from its image. It also opens the Memorables Vault: interactive web components for vanilla JavaScript, React and Webflow, each under 8 KB gzipped with zero dependencies. It is for designers, art directors and design engineers who want real references, more works like the ones they love and a design direction to build from, without leaving the assistant they already work in.

## Endpoint

```
https://mcp.memorabl.es/mcp
```

- **Transport:** remote, Streamable HTTP. Nothing to install, no API key.
- **Authentication:** OAuth 2.0. The first time you connect, Memorables opens in your browser: sign in if asked, then choose Connect.
- **Access:** a paid Memorables plan, billed by the year or by the quarter ([plans and prices](https://memorabl.es/pricing)). Browsing memorabl.es stays free, and access stops by itself if the subscription ends.
  - **Plus:** the 11 tools that search and read (the archive, your collections, the Vault's component pages), 100 calls a month, up to 6 works per search.
  - **Pro and Studio:** all 17 tools and the 4 guided prompts with no monthly allowance, up to 12 works per search, writing to your collections, `design_direction`, `look_at_works` and the Vault's code through `get_vault_code` (20 code requests a day).

## Setup

### Claude Code

```sh
claude mcp add --transport http memorables https://mcp.memorabl.es/mcp
```

Then, in Claude Code, type `/mcp`, choose `memorables`, and choose Connect in the Memorables window that opens.

### Claude (claude.ai and desktop)

1. Open Claude, then [Settings › Connectors](https://claude.ai/settings/connectors).
2. Add a custom connector named Memorables and paste `https://mcp.memorabl.es/mcp`.
3. Choose Connect in Claude, then Connect in the Memorables window that opens.

Memorables is also listed in [Claude's connector directory](https://claude.ai/directory/memorables).

### Cursor

Use **Add to Cursor** on [memorabl.es/mcp](https://memorabl.es/mcp): Cursor opens with Memorables ready to install. Choose Install, then Connect in the Memorables window that opens.

Nothing opened? In Cursor, open Settings › MCP and add the address, or add it to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memorables": {
      "url": "https://mcp.memorabl.es/mcp"
    }
  }
}
```

### ChatGPT

1. In ChatGPT, turn on Developer mode under Settings › Apps & Connectors.
2. Create a connector named Memorables with the address `https://mcp.memorabl.es/mcp`.
3. In the Memorables window that opens, choose Connect.

### Codex

```sh
codex mcp add memorables --url https://mcp.memorabl.es/mcp
```

Or add the address in the MCP servers of the Codex app. Codex asks you to sign in the first time it calls Memorables.

### VS Code, Cline, Windsurf, Grok, Raycast and other clients

- **VS Code (GitHub Copilot):** run **MCP: Add Server** from the Command Palette, choose HTTP and paste the address. Copilot uses it in agent mode.
- **Cline:** open MCP Servers › Remote Servers, name the server Memorables and paste the address.
- **Windsurf:** open Settings › Cascade › MCP Servers, add a custom server and paste the address.
- **Grok:** open Connectors, add a custom connector and paste the address.
- **Any other client** that supports remote MCP servers, Raycast included: add a remote MCP server with `https://mcp.memorabl.es/mcp`. Sign-in runs through OAuth.

## Tools

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `search_works` | Searches the works by what they show or are about, or by creator or studio; a broader term finds the narrower ones (“webgl” finds the Three.js works). Filters by dominant color, measured from each work's palette: one of 14 canonical colors (red, coral, orange, yellow, green, teal, blue, purple, pink, brown, beige, white, grey, black) or a hex. When nothing matches exactly, the closest related works come back instead. Up to 12 works, best first, each with its creator, caption, a still and its page. | `query`, `category`, `tool`, `technique`, `style`, `format`, `color`, `kind` (`video` or `image`), `sort` (`relevant` or `newest`), `limit` |
| `get_work` | Everything about one work: creator and their page, category, caption, context, a written description of its picture or its motion, its canonical `colors` and hex `palette`, tags grouped by family, date, original post and a still. | `work` (page URL or slug) |
| `list_categories` | The nine categories, with how many works each holds and their page. | none |
| `list_topics` | The topic pages (UI animation, kinetic typography, logo animation, glassmorphism, WebGL…): themes that cut across categories, with their counts and pages. | none |
| `get_topic` | One topic: what it is about and its works, newest first. | `topic` (slug, name or page), `limit`, `offset` |
| `get_creator` | A designer, studio or brand: their page, website and works, newest first. | `creator` (name, former name, id or page), `limit` |
| `similar_works` | Works that look like, or share the theme of, the works given, as “More like this” does on a work's page; or works in the spirit of one of your collections that are not in it yet. Closest first. | `works` (1 to 5) or `collection`, `limit` |
| `look_at_works` | Returns small (~540 px) preview stills of up to four works, each paired with its creator credit and Memorables page link, so the assistant can judge color, mood, composition and style without fetching full-resolution assets or videos. | `works` (1 to 4) |
| `design_direction` | Reads works, or one of your collections, as one direction to build from: what they share (tools, techniques, styles, formats, colors, subjects), the hex palette they add up to with its dominant color families, how each looks and moves, their creators credited, and up to four works close to them all. | `works` (1 to 8) or `collection` |
| `list_collections` | Your collections, last changed first, private ones included. | none |
| `get_collection` | One of your collections and its works, in your order. | `collection`, `limit`, `offset` |
| `create_collection` | Creates a collection in your account, public unless you ask for a private one. | `name`, `description`, `private` |
| `add_to_collection` | Adds up to 20 works at the top of one of your collections; a work already there is left as it is. | `collection`, `works` (1 to 20) |
| `remove_from_collection` | Takes up to 20 works out of one of your collections. The works stay on Memorables; the collection itself is never deleted. | `collection`, `works` (1 to 20) |
| `list_vault_components` | The components of the Memorables Vault (3D galleries, carousels, scroll effects, type in motion), each with what it is, where it runs and what it weighs gzipped. Narrow by family or by words such as “carousel” or “globe”. | `family`, `query` |
| `get_vault_component` | One Vault component in full: when to use it, where it runs (vanilla JavaScript, React, Webflow), its weight, its settings with their ranges, its topics and its page. | `component` (slug, name or page) |
| `get_vault_code` | The code of one Vault component in one format (React by default, vanilla JavaScript or Webflow), with the theme and settings you ask for written into it, and the steps to install it. | `component`, `format`, `theme` (`dark` or `light`), `values`, `text` |

Fourteen tools only read. `create_collection`, `add_to_collection` and `remove_from_collection` change your collections, and only when you ask. The server cannot rename or delete a collection, and it cannot touch your account.

Six tools are part of Pro and Studio: `design_direction`, `look_at_works`, the three that write to a collection and `get_vault_code`. A Plus member who calls one gets an answer naming the plan it belongs to; the list of tools is the same on every plan.

Works are named by their Memorables page (`https://memorabl.es/work/…`) or the slug that ends it. A search or a list returns at most 12 works (6 per search on Plus): enough to choose from.

### Guided prompts

Clients that show MCP prompts (Claude and Cursor list them as commands) offer four, with Pro and Studio:

| Prompt | What it does | Arguments |
| --- | --- | --- |
| `build_moodboard` | Searches for a brief, looks at the best candidates, then makes a collection of the works chosen, each credited. | `brief`, `category`, `private` |
| `art_direction_brief` | Synthesizes a collection or several works into an original art direction brief: shared palette, type, layout, motion and interaction principles, tools and credited references (never to clone a single piece). | `collection` or `works`, `goal` |
| `expand_collection` | Finds works in the spirit of one of your collections and proposes them; nothing is added until you say which. | `collection`, `count` |
| `add_vault_component` | Picks a Memorables Vault component for a goal, reads its controls and returns tuned code (React, vanilla JS or Webflow) ready to integrate. | `goal`, `format`, `theme` |

## Example prompts

1. **A landing page direction.** “Find dark-mode landing pages built with WebGL or Three.js on Memorables, run `design_direction` on the four strongest, and give me a direction for our product's landing page: layout, type, motion principles and credited references.”
2. **Kinetic type references.** “Search Memorables for kinetic typography, videos only, look at the best four stills, and tell me what each piece does with rhythm, timing and easing.”
3. **A collection for a client.** “Create a private collection called Northwind moodboard and add eight minimal, monochrome branding works from Memorables, with no more than two by the same studio.”
4. **Similar works to a reference.** “Find six works similar to https://memorabl.es/work/voice-effect-for-swiftui and say in one line what each shares with it.”
5. **A design brief.** “Turn my collection Onboarding refs into a design brief for a SwiftUI onboarding: the idea in one sentence, a palette with approximate hex values, type, motion timing and easing, what to avoid, and the references with their creators.”
6. **A Vault component in a project.** “List the 3D galleries in the Memorables Vault, show me Globe's settings with `get_vault_component`, then get Globe in React with the light theme through `get_vault_code` and add it to `app/gallery/page.tsx`. For the Webflow site, get Bend Rail in the Webflow format.”

## Credit and ethics

Memorables curates and credits; it does not own the works. Every result names its creator and links its Memorables page, which links the original post, and an assistant using this server is asked to do the same whenever it shows a work. The server serves small (~540 px) preview stills and curation notes, never full-resolution files, video files or bulk exports, and never uses works to train AI models. Browsing memorabl.es stays free for everyone: paid plans fund the search and collection tools, remote MCP hosting and the Memorables Vault, never the resale of featured works. If a creator corrects a credit or removes a work from Memorables, the change reaches the MCP server within minutes; requests can be sent via [memorabl.es/copyright](https://memorabl.es/copyright) or `hey@memorabl.es`. Use the works to inspire original work: study what they do, then make your own. Never clone or recreate a single piece.

The Vault's code is licensed to the Pro or Studio member for unlimited personal and client projects while subscribed, and stays perpetually licensed for projects built during an active plan. It is not to be resold, shared, or bundled into a kit or a template ([Plus, Pro & Studio terms](https://memorabl.es/pro-terms)).

**Privacy:** Memorables does not store your AI conversations. The MCP server only reads or updates your collections when you ask. It logs which tool was called under a short one-way print of your account, never your name or what you asked, and counts Plus calls and Vault code requests against your plan's allowance. You can disconnect any assistant at any time in your Memorables account under `Settings › MCP` ([Privacy policy](https://memorabl.es/privacy)).

## Links

- Documentation and connection: [memorabl.es/mcp](https://memorabl.es/mcp)
- The gallery: [memorabl.es](https://memorabl.es)
- The Vault, Memorables' interactive web components: [memorabl.es/vault](https://memorabl.es/vault)
- Plans and prices: [memorabl.es/pricing](https://memorabl.es/pricing)
- Terms of Service: [memorabl.es/terms](https://memorabl.es/terms)
- Plus, Pro & Studio Terms (including Vault license): [memorabl.es/pro-terms](https://memorabl.es/pro-terms)
- Privacy Policy: [memorabl.es/privacy](https://memorabl.es/privacy)
- Copyright & creator requests: [memorabl.es/copyright](https://memorabl.es/copyright)
- Official MCP Registry: `es.memorabl/memorables` (manifest in [`server.json`](server.json))
- Glama: [glama.ai/mcp/connectors/es.memorabl/memorables](https://glama.ai/mcp/connectors/es.memorabl/memorables)

## License

The files in this repository (`README.md`, `server.json`, `LICENSE`) are released under the [MIT License](LICENSE). The license covers these repository files only: not the works featured on Memorables, which belong to their creators, nor the Memorables Vault component code, which is governed by the commercial license in [memorabl.es/pro-terms](https://memorabl.es/pro-terms).
