# Design MCP Server — Memorables

The best curated design inspiration, hand-picked from across the internet and credited to its creators, plus interactive components for React, JavaScript and Webflow. Memorables MCP brings both to Claude, Claude Code, Cursor, ChatGPT, Codex, Antigravity and any MCP client. It reads the hand-picked works of [Memorables](https://memorabl.es) (web, interface, motion, 3D, experimental, branding, typography, illustration and product design), each credited to its creator, linked to its original post and tagged with 14 canonical colors and the real hex palette extracted from its image. It also opens the [Memorables Vault](https://memorabl.es/vault): interactive web components for vanilla JavaScript, React and Webflow, each tuned in a live studio, exported as clean code with your settings written in, and tested on desktop and phone; each component's page says what it weighs and what it needs. It is built for designers, art directors, design engineers and teams who want real visual references, shared moodboards and a concrete design direction to build from, without leaving the assistant they already work in.

## Setup by AI client

Dedicated setup guides with copyable config and agent rules:

- [Cursor setup guide](https://memorabl.es/mcp/cursor)
- [Claude Code setup guide](https://memorabl.es/mcp/claude-code)
- [Claude connector guide](https://memorabl.es/mcp/claude)
- [ChatGPT connector guide](https://memorabl.es/mcp/chatgpt)
- [Codex setup guide](https://memorabl.es/mcp/codex)

### Claude Code

```sh
claude mcp add --transport http memorables https://mcp.memorabl.es/mcp
```

Then, inside Claude Code, type `/mcp`, choose `memorables`, and choose Connect in the Memorables window that opens. Full guide: [memorabl.es/mcp/claude-code](https://memorabl.es/mcp/claude-code).

### Cursor

Use **Add to Cursor** on [memorabl.es/mcp/cursor](https://memorabl.es/mcp/cursor): Cursor opens with Memorables ready to install. Choose Install, then Connect in the Memorables window that opens.

Or open Settings › MCP in Cursor and add the address, or paste into `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memorables": {
      "url": "https://mcp.memorabl.es/mcp"
    }
  }
}
```

### Claude (claude.ai and Desktop)

1. Open Claude, then [Settings › Connectors](https://claude.ai/settings/connectors).
2. Add a custom connector named Memorables and paste `https://mcp.memorabl.es/mcp`.
3. Choose Connect in Claude, then Connect in the Memorables window that opens.

Memorables is also listed in [Claude's connector directory](https://claude.ai/directory/memorables). Full guide: [memorabl.es/mcp/claude](https://memorabl.es/mcp/claude).

### ChatGPT

1. In ChatGPT, turn on Developer mode under Settings › Apps & Connectors.
2. Create a connector named Memorables with the address `https://mcp.memorabl.es/mcp`.
3. In the Memorables window that opens, choose Connect.

Full guide: [memorabl.es/mcp/chatgpt](https://memorabl.es/mcp/chatgpt).

### Codex

```sh
codex mcp add memorables --url https://mcp.memorabl.es/mcp
```

Or add the address in the MCP servers of the Codex app. Codex asks you to sign in the first time it calls Memorables. Full guide: [memorabl.es/mcp/codex](https://memorabl.es/mcp/codex).

### Antigravity

The [`antigravity/`](antigravity/) folder is an Antigravity plugin: the Memorables MCP server and the `memorables-design-inspiration` skill. Clone this repository, then install it:

```sh
agy plugin install ./design-inspiration-mcp/antigravity
```

Or add the server alone to `~/.gemini/config/mcp_config.json`:

```json
{ "mcpServers": { "memorables": { "serverUrl": "https://mcp.memorabl.es/mcp" } } }
```

Antigravity opens Memorables in your browser the first time a tool runs: sign in, then choose Connect.

### VS Code, Cline, Windsurf, Grok, Raycast and other clients

- **VS Code (GitHub Copilot):** run **MCP: Add Server** from the Command Palette, choose HTTP and paste `https://mcp.memorabl.es/mcp`. Copilot uses it in agent mode.
- **Cline:** open MCP Servers › Remote Servers, name the server Memorables and paste the address.
- **Windsurf:** open Settings › Cascade › MCP Servers, add a custom server and paste the address.
- **Grok:** open Connectors, add a custom connector and paste the address.
- **Any other client** supporting remote Streamable HTTP MCP servers (including Raycast): add `https://mcp.memorabl.es/mcp` and sign in via OAuth 2.0.

## Endpoint

```
https://mcp.memorabl.es/mcp
```

- **Transport:** remote, Streamable HTTP. Nothing to install, no API key.
- **Authentication:** OAuth 2.0. The first time you connect, Memorables opens in your browser: sign in if asked, then choose Connect.
- **Discovery:** server card at [`https://memorabl.es/.well-known/mcp/server-card.json`](https://memorabl.es/.well-known/mcp/server-card.json) and [`https://mcp.memorabl.es/.well-known/mcp/server-card.json`](https://mcp.memorabl.es/.well-known/mcp/server-card.json), and machine-readable Markdown guide at [`https://memorabl.es/mcp.md`](https://memorabl.es/mcp.md).
- **Version:** 1.3.0 (18 tools, 4 guided prompts, 3 resources).
- **Access** · Every tool, prompt and resource, including `get_vault_code`, is included with **Pro** and **Team** billed monthly or yearly. Any account can sign in to see the available tools. Calling them requires an active subscription to one of these plans.
  - **Pro** costs €29 a month or €204 a year for one person. Billed yearly, it opens every interactive component in the Vault. Billed monthly, it opens 10 of them a month. Each one counts once, then stays open for as long as you have Pro.
  - **Team** costs €312 per seat a year, starting at two seats. Each member can use MCP and the Vault and read shared team collections.
  - [Prices and plan details](https://memorabl.es/pricing) exclude VAT. On the website, no work, topic or creator page needs an account. A free account opens up to 200 works in [Explore](https://memorabl.es), 100 in each category and 12 results per search, and includes 20 saves and two public collections. You can try [Fling](https://memorabl.es/vault/fling) on the website and get its code there with a free account. Getting it through MCP requires Pro or Team, and it never counts toward the 10.

## Finding an interaction

For cursor-responsive typography on a minimal white website, call `search_works` with these arguments.

```json
{"query":"typography that reacts to the cursor","category":"Web","style":"minimal","color":"white","kind":"video","limit":5}
```

If `works` is empty, check `related_works` for suggestions. Read the match evidence before describing what the work does. Treat `hints` as possibilities and `unconfirmed` as details still to verify. For example, open [Gooey Title by Dwayne](https://memorabl.es/work/gooey-title) to see how the cursor merges with the letters. Use `get_work` for the credit and description, then watch the linked piece to check the timing.

## Ready-to-drop agent rules & skill

Install the agent skill directly across supported coding agents (Claude Code, Cursor, Codex, Antigravity):

```sh
npx skills add memorabl-es/design-inspiration-mcp --skill memorables-design-inspiration
```

Or drop one of the rule files from [`rules/`](rules/) into your repository so your AI coding agent checks real design references and Vault components before scaffolding UI:

- [`rules/CLAUDE.md`](rules/CLAUDE.md) — for Claude Code projects
- [`rules/cursor-memorables.mdc`](rules/cursor-memorables.mdc) — drop into `.cursor/rules/memorables.mdc`
- [`rules/AGENTS.md`](rules/AGENTS.md) — for OpenAI Codex and AGENTS.md-compatible coding agents

## Tools

| Tool | What it does | Main inputs |
| --- | --- | --- |
| `search_works` | Searches the archive from a request written in a sentence, by what works show or are about, or by creator or studio; a broader term finds narrower ones ("webgl" finds Three.js works). Filters by dominant color measured from each work's palette: one of 14 canonical colors (`red`, `coral`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`, `brown`, `beige`, `white`, `grey`, `black`) or a hex value. If there are no exact matches, the closest works come in `related_works`, each saying in `match` what it has from the request and what it lacks, while `works` stays empty. Up to 12 works a call, best first, each with its creator, caption, date, a still and its page; `offset` reads the next ones, 48 works at most for one search. | `query`, `category`, `tool`, `technique`, `style`, `format`, `color`, `kind` (`video` or `image`), `sort` (`relevant` or `newest`), `limit`, `offset` |
| `get_work` | Everything about one work: creator and their page, category, caption, context, a written description of its picture or motion, its canonical `colors` and real hex `palette`, tags grouped by family, date, original post and a still. | `work` (page URL or slug) |
| `list_categories` | The categories, each with its page. | none |
| `list_topics` | The topic pages (UI animation, kinetic typography, logo animation, glassmorphism, WebGL, AI interfaces…): themes that cut across categories, each with its page. | none |
| `get_topic` | One topic: what it is about and its works. By default (`scope: "page"`) exactly the works its page on memorabl.es shows, in the page's order, with the page's address, and `next_page` when another follows; `scope: "archive"` gives the topic's latest works, newest first, 48 at most. Contradictory requests (a page's address with another `page`, or with the archive) are refused. | `topic` (slug, name or page), `scope`, `page`, `limit`, `offset` |
| `get_creator` | A designer, studio or brand: their page, website and works, newest first, page after page with `offset`. | `creator` (name, former name, id or page), `limit`, `offset` |
| `similar_works` | Works that look like, or share the theme of, the works given, as "More like this" does on a work's page; or works in the spirit of one of your collections that are not in it yet. Closest first, page after page with `offset`. | `works` (1 to 5) or `collection`, `limit`, `offset` |
| `look_at_works` | Returns small (~540 px) pictures of up to four works: a still for an image, and for a video four frames along its motion in one picture, so the assistant sees how it moves. Always pictures, never a video file. Each is paired with its creator credit and Memorables page link, so the assistant can judge color, mood, composition, style and motion without fetching full-resolution assets. | `works` (1 to 4) |
| `show_works` | Shows up to four works in the conversation itself, each with its title, its creator and one sentence on why it fits. In Claude, the videos play right there. In a terminal or a code editor, the assistant writes the same works out with their links. | `works` (1 to 4, each with `work` and an optional `why`) |
| `design_direction` | Reads works, or one of your collections, as one direction to build from: what they share (tools, techniques, styles, formats, colors, subjects), the real hex palette they add up to with dominant color families, how each looks and moves, their creators credited, and up to four works close to them all. | `works` (1 to 8) or `collection` |
| `list_collections` | Your collections (including private collections and, on Team plans, shared team collections), last changed first. | none |
| `get_collection` | One of your personal or team collections and its works, in your order. | `collection`, `limit`, `offset` |
| `create_collection` | Creates a collection in your account, public unless you ask for a private one. | `name`, `description`, `private` |
| `add_to_collection` | Adds up to 20 works at the top of one of your collections; a work already there is left as it is. | `collection`, `works` (1 to 20) |
| `remove_from_collection` | Takes up to 20 works out of one of your collections. The works stay on Memorables; the collection itself is never deleted. | `collection`, `works` (1 to 20) |
| `list_vault_components` | The interactive components of the Memorables Vault (3D galleries, carousels, scroll effects, cursor trails, type in motion), each with what it is, where it runs, what it weighs gzipped, its collection, 2D or 3D, and whether it is free on the website. Ask in plain words ("React 3D carousel", "Fling", "free", "at most 8 KB") or narrow by facets: the 12 that fit best come back. | `query`, `family`, `collection`, `platform`, `dimension`, `renderer`, `dependency`, `free`, `max_gzip_bytes`, `limit`, `offset` |
| `get_vault_component` | One Vault component in full: when to use it, where it runs (vanilla JavaScript, React, Webflow), its weight, its settings with their ranges, its topics and its page. | `component` (slug, name or page) |
| `get_vault_code` | The code of one Vault component in one format (React TSX by default, vanilla JavaScript or Webflow), with the theme and settings you ask for written into it, and the steps to install it. It says which setting it did not apply, and why. Use `react`, `vanilla` or `webflow` for `format`. Pro and Team include up to 20 code requests a day on either billing cycle. With Pro billed monthly, a component you have not opened yet counts as one of your 10 for the month: nothing is sent until you agree. | `component`, `format`, `theme` (`dark` or `light`), `values`, `text`, `confirm_open` (Pro billed monthly) |

Fifteen tools only read. `create_collection`, `add_to_collection` and `remove_from_collection` change your collections, and only when you ask. The server cannot rename or delete a collection, and it cannot touch your account.

Works are named by their Memorables page (`https://memorabl.es/work/...`) or the slug that ends it. A search or list returns up to 12 works at a time: enough to choose from cleanly.

### Resources

Clients that read MCP resources can attach these read-only documents as context (Pro and Team, like every tool):

| Resource | What it holds |
| --- | --- |
| `memorables://catalog/summary` | What the catalogue covers: its categories and the Vault's collections with their pages, the server's and the catalogue's versions. |
| `memorables://topics` | The topic pages: the name and the address of each. To read a topic's works, use `get_topic`. |
| `memorables://vault/catalog` | How the Vault's interactive components are organized: collections with their pages, families, platforms and the license. To find a component, use `list_vault_components`. |

The works themselves are on [memorabl.es](https://memorabl.es).

Example answers, generated from the live catalogue and dated, are in [`examples/`](examples/): [`get-topic.json`](examples/get-topic.json), [`get-work.json`](examples/get-work.json), [`list-vault-components.json`](examples/list-vault-components.json). An agent skill describing the whole workflow is in [`SKILL.md`](SKILL.md).

### Guided prompts

Clients that expose MCP prompts (such as Claude, Claude Code and Cursor) include four guided workflows:

| Prompt | What it does | Arguments |
| --- | --- | --- |
| `build_moodboard` | Searches for a brief, visually inspects the best candidates, then builds a collection of the works chosen, each credited. | `brief`, `category`, `private` |
| `art_direction_brief` | Synthesizes a collection or several works into an original art direction brief: shared hex palette, typography, layout, motion and interaction principles, tools and credited references (never to clone a single piece). | `collection` or `works`, `goal` |
| `expand_collection` | Finds works in the spirit of one of your personal or team collections and proposes them; nothing is added until you say which. | `collection`, `count` |
| `add_vault_component` | Picks a Memorables Vault component for a goal, reads its controls and returns tuned code (React, vanilla JS or Webflow) ready to integrate. | `goal`, `format`, `theme` |

## Example prompts

1. **A landing page direction.** "Find dark-mode landing pages built with WebGL or Three.js on Memorables, run `design_direction` on the four strongest, and give me a direction for our product's landing page: layout, type, real hex palette, motion principles and credited references."
2. **Kinetic type references.** "Search Memorables for kinetic typography, videos only, look at the best four stills, and tell me what each piece does with rhythm, timing and easing."
3. **A collection for a client.** "Create a private collection called Northwind moodboard and add eight minimal, monochrome branding works from Memorables, with no more than two by the same studio."
4. **Similar works to a reference.** "Find six works similar to https://memorabl.es/work/voice-effect-for-swiftui and say in one line what each shares with it."
5. **Turn a team collection into UI tokens.** "Open our shared team collection on Memorables, run `design_direction` on its works, and map the shared visual grammar and hex palette to CSS variables in this project."
6. **A Vault component in a project.** "List the 3D galleries in the Memorables Vault, show me Globe's settings with `get_vault_component`, then fetch Globe in React with the dark theme through `get_vault_code` and add it to `app/gallery/page.tsx`."

## Credit and ethics

Memorables curates and credits; it does not own the works. Every result names its creator and links its Memorables page, which links the original post, and an assistant using this server is asked to do the same whenever it shows a work. The server gives the assistant small (~540 px) preview pictures (a still, or four frames of a video in one picture) and curation notes, never full-resolution files, video files or bulk exports. When a video plays in the conversation, it streams from Memorables. The server also tells assistants never to download a work or reproduce it as it is. Memorables never uses works to train AI models. Every work's page on memorabl.es is free to open. Paid plans fund the search and collection tools, remote MCP hosting, shared team workspaces and the Memorables Vault, never the resale of featured works. If a creator corrects a credit or removes a work from Memorables, the change reaches the MCP server within minutes; requests can be sent via [memorabl.es/copyright](https://memorabl.es/copyright) or `hey@memorabl.es`. Use the works to inspire original work: study what they do, then make your own. Never clone or recreate a single piece.

The Vault's code is licensed to the Pro or Team member for unlimited personal and client projects while subscribed, and stays perpetually licensed for projects built during an active plan. It is not to be resold, shared or bundled into a kit or template. You may adapt a component within a project, but you may not use its code to create new components for a library, kit or template, even a private one ([Pro and Team terms](https://memorabl.es/pro-terms)).

**Privacy:** Memorables does not store your AI conversations. The MCP server only reads or updates your collections when you ask. It logs which tool was called under a short one-way print of your account, never your name or what you asked, and counts daily Vault code requests against your plan's allowance. To limit how much of the archive one account can copy, it keeps a short code for each work it lists for you, for as long as your account exists. You can disconnect any assistant at any time in your Memorables account under `Settings › MCP` ([Privacy policy](https://memorabl.es/privacy)).

## Links

- Documentation and connection: [memorabl.es/mcp](https://memorabl.es/mcp) · Agent Markdown guide: [memorabl.es/mcp.md](https://memorabl.es/mcp.md)
- Setup guides: [Cursor](https://memorabl.es/mcp/cursor) · [Claude Code](https://memorabl.es/mcp/claude-code) · [Claude](https://memorabl.es/mcp/claude) · [ChatGPT](https://memorabl.es/mcp/chatgpt) · [Codex](https://memorabl.es/mcp/codex)
- The gallery: [memorabl.es](https://memorabl.es)
- The Vault (interactive web components): [memorabl.es/vault](https://memorabl.es/vault) · [React](https://memorabl.es/vault/react-components) · [Webflow](https://memorabl.es/vault/webflow-components) · [AI coding](https://memorabl.es/vault/ai-components)
- Plans and prices: [memorabl.es/pricing](https://memorabl.es/pricing)
- Terms of Service: [memorabl.es/terms](https://memorabl.es/terms)
- Pro and Team Terms (including Vault license): [memorabl.es/pro-terms](https://memorabl.es/pro-terms)
- Privacy Policy: [memorabl.es/privacy](https://memorabl.es/privacy)
- Copyright & creator requests: [memorabl.es/copyright](https://memorabl.es/copyright)
- Official MCP Registry: `es.memorabl/memorables` (manifest in [`server.json`](server.json))
- Claude Connector Directory: [claude.ai/directory/memorables](https://claude.ai/directory/memorables)
- Glama: [glama.ai/mcp/connectors/es.memorabl/memorables](https://glama.ai/mcp/connectors/es.memorabl/memorables)

## License

The files in this repository (`README.md`, `SKILL.md`, `server.json`, `rules/*`, `examples/*`, `LICENSE`) are released under the [MIT License](LICENSE). The license covers these repository files only: not the works featured on Memorables, which belong to their creators, nor the Memorables Vault component code, which is governed by the commercial license in [memorabl.es/pro-terms](https://memorabl.es/pro-terms).
