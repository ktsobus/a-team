# A-Team

My collection of Claude Code and Codex skills, plugins, and MCP servers. Everything installed on my machine is listed here, used or not. Some might be useful to you, some might be too specific. Feel free to grab what you need.

## Skills in this repo

| Skill | Path | Used by |
| --- | --- | --- |
| html | `skills/html/` | Claude Code |
| ux-interface-design | `skills/ux-interface-design/` | Claude Code |
| html-in-canvas | `skills/html-in-canvas/` | Claude Code |
| impasto-wallpaper | `skills/impasto-wallpaper/` | Codex |

Credit for html skill [@stolinski](https://github.com/stolinski/s-stack).

`impasto-wallpaper` ships without its three reference PNGs (~46 MB). Drop your own into `references/bleu.png`, `references/westminster.png`, `references/white-slopes.png` or edit the SKILL.md.

## Skills installed via `npx skills add`

Live in `~/.agents/skills/`, symlinked into `~/.claude/skills/`. Install with `npx skills add <source>`.

| Skill | Source |
| --- | --- |
| brandkit | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| design-taste-frontend | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| gpt-taste | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| find-skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| gsap-core, gsap-frameworks, gsap-performance, gsap-plugins, gsap-react, gsap-scrolltrigger, gsap-timeline, gsap-utils | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) |
| impeccable (4.1.3, plus 4 agents and PostToolUse/Stop hooks in both Claude Code and Codex) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |

## Plugins

### Claude Code

Marketplaces: `claude-plugins-official`, [ponytail](https://github.com/DietrichGebert/ponytail), [caveman](https://github.com/JuliusBrussee/caveman), [diagram-design](https://github.com/cathrynlavery/diagram-design), [obsidian-skills](https://github.com/kepano/obsidian-skills), [ppt-master](https://github.com/hugohe3/ppt-master).

| Plugin | Install | What it does |
| --- | --- | --- |
| [caveman](https://github.com/JuliusBrussee/caveman) | `/plugin install caveman@caveman` (see `plugins/caveman/`) | Cuts token usage ~75% by dropping filler, keeps technical accuracy |
| [ponytail](https://github.com/DietrichGebert/ponytail) | `/plugin install ponytail@ponytail` | Lazy senior dev: YAGNI, stdlib first, shortest diff |
| [superpowers](https://github.com/anthropics/claude-plugins-official) | `/plugin install superpowers@claude-plugins-official` | Process skills: brainstorming, TDD, debugging, plans, code review |
| [context7](https://github.com/anthropics/claude-plugins-official) | `/plugin install context7@claude-plugins-official` | Up-to-date library docs via MCP |
| [frontend-design](https://github.com/anthropics/claude-plugins-official) | `/plugin install frontend-design@claude-plugins-official` | Distinctive, non-templated UI design guidance |
| [skill-creator](https://github.com/anthropics/claude-plugins-official) | `/plugin install skill-creator@claude-plugins-official` | Create, eval, and optimize skills |
| [obsidian](https://github.com/kepano/obsidian-skills) | `/plugin install obsidian@obsidian-skills` | Obsidian markdown, bases, canvas, CLI, defuddle |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | `/plugin install diagram-design@diagram-design` | Diagram design (installed local-scope only) |
| [ppt-master](https://github.com/hugohe3/ppt-master) | `/plugin install ppt-master@ppt-master` | PowerPoint generation (installed project-scope only) |
| [andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | see `plugins/andrej-karpathy-skills/` | Karpathy's guidelines to reduce common LLM coding mistakes |
| [claude-hud](https://www.npmjs.com/package/claude-hud) | `npx claude-hud` | Status line: context, cost, tools, agents, plus caveman/ponytail mode badges |

### Codex

Same third-party plugins as Claude Code (caveman, ponytail, superpowers, context7, frontend-design, skill-creator, obsidian) via `codex plugin` marketplaces, plus OpenAI bundled ones:

| Plugin | Marketplace | What it does |
| --- | --- | --- |
| browser | openai-bundled | ChatGPT in-app browser for localhost testing |
| codex-app-tools | openai-bundled | Codex desktop app tools over local MCP |
| sites | openai-bundled | Build and deploy websites with Sites |
| unified-computer-use | openai-bundled | App-managed browser automation runtime |
| visualize | openai-bundled | Interactive charts, maps, diagrams, 3D, UI previews |
| documents | openai-primary-runtime | Word / Google Docs artifacts |
| pdf | openai-primary-runtime | Read, create, render, verify PDFs |
| presentations | openai-primary-runtime | Slide decks |
| spreadsheets | openai-primary-runtime | Excel / Google Sheets workbooks |
| template-creator | openai-primary-runtime | Personal templates from files and links |
| adobe, canva, figma, github, openai-templates, plugin-management | openai-curated-remote | Cached, not enabled |

## MCP servers

| Server | Where | Config |
| --- | --- | --- |
| playwright | Claude Code (`~`, `~/projects`), Codex | `npx @playwright/mcp@latest` |
| blender | Claude Code (`~`), Codex | `uvx blender-mcp` |
| node_repl | Codex (bundled with desktop app) | ships with ChatGPT desktop |
| Context7, Excalidraw, Gamma, Gmail, Google Calendar, Google Drive, Mermaid Chart | Claude Code via claude.ai connectors | enabled in claude.ai settings |

Claude Code:

```sh
claude mcp add playwright -- npx @playwright/mcp@latest
claude mcp add blender -- uvx blender-mcp
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.playwright]
command = "npx"
args = ["@playwright/mcp@latest"]

[mcp_servers.blender]
command = "uvx"
args = ["blender-mcp"]
```
