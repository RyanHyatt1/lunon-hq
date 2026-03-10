# Lunon HQ Design

Personal agent swarm command center. Electron desktop app for managing AI agents that run Lunon's operations.

## Architecture

Simple Electron app, no build pipeline.

```
lunon-hq/
├── main.js            # Electron main process
├── preload.js         # contextBridge for electron-store IPC
├── package.json       # electron + electron-store + electron-builder
└── src/
    └── index.html     # Full app UI + logic (single file)
```

- Frameless BrowserWindow with `titleBarStyle: 'hiddenInset'` on Mac
- `window.electronAPI` bridge via preload for persistent storage
- All UI, API calls, and state in vanilla JS (no framework)
- Direct API calls to Anthropic/OpenAI from renderer
- Persistence via electron-store: conversations, agent configs, API keys

## Agent Hierarchy

```
NEXUS (Master Controller) — Claude Opus 4.6
  ├── SCOUT (Market Intelligence) — Claude Sonnet 4
  ├── FORGE (Content & Strategy) — Claude Sonnet 4
  ├── OPS (Operations & Scheduling) — Claude Haiku 4.5
  ├── CIPHER (Data Analysis) — GPT-4o
  └── [Custom agents added on the fly]
```

## Data Flow

1. User types message → append to agent's conversation history
2. Route by model prefix: `claude-*` → Anthropic API, otherwise → OpenAI API
3. Receive response → append to history → persist via electron-store
4. Update activity feed in right panel

Conversation history capped at 20 messages per agent.

## API Integration

**Anthropic:** POST `https://api.anthropic.com/v1/messages` with `x-api-key`, `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`.

**OpenAI:** POST `https://api.openai.com/v1/chat/completions` with `Authorization: Bearer [key]`.

## UI Layout (3-column)

- **Left sidebar (260px):** Agent list. NEXUS pinned top with gradient. Sub-agents with color-coded avatars, name, role, model badge, status indicator. +Add Agent button.
- **Center:** Chat interface. User messages (blue), agent responses (dark card). Auto-scroll. Textarea with Enter-to-send. Welcome screen when no agent selected.
- **Right panel (320px):** Tabbed — SWARM (agent status grid), FEED (activity log), CONFIG (API key inputs).
- **Title bar:** Custom frameless. "LUNON HQ" gradient text. Green pulse dot + agent count.
- **Add Agent modal:** Name, role, model dropdown, system prompt, color picker (8 presets).

## Visual Design

- Dark mission-control aesthetic
- JetBrains Mono monospace throughout
- Backgrounds: #06060b, #0c0c14
- Blue-purple gradient accents for NEXUS
- Each sub-agent has unique accent color
- Subtle glow effects, pulse animations on status indicators

## Default Agents

| Agent | Model | Color | Role |
|-------|-------|-------|------|
| NEXUS | claude-opus-4-6 | #4466ff | Master Controller |
| SCOUT | claude-sonnet-4-20250514 | #00ddff | Market Intelligence |
| FORGE | claude-sonnet-4-20250514 | #8844ff | Content & Strategy |
| OPS | claude-haiku-4-5-20251001 | #00ff88 | Operations & Scheduling |
| CIPHER | gpt-4o | #ff8844 | Data Analysis |

## Phase 1 Scope

- Master agent + sub-agent chat with individual histories
- Unique voice/role/model/color per agent
- Add/remove custom agents via modal
- Mixed model support (Claude + GPT)
- Swarm status dashboard
- Activity feed
- Local persistence
- API key configuration

## Phase 2 (Future)

- Auto-delegation from NEXUS
- OpenClaw integration
- Tool use / MCP
- Voice I/O
- Agent-to-agent messaging
