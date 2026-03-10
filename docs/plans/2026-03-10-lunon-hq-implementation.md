# Lunon HQ Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a native Electron desktop app — a personal agent swarm command center with multi-model AI chat, dark mission-control UI, and local persistence.

**Architecture:** Frameless Electron app with a single `index.html` containing all HTML/CSS/JS. Main process creates the window, preload script bridges electron-store for persistence, renderer handles UI and direct API calls to Anthropic/OpenAI.

**Tech Stack:** Electron, electron-store, vanilla HTML/CSS/JS, JetBrains Mono font, Anthropic Messages API, OpenAI Chat Completions API.

---

### Task 1: Project Scaffolding

**Files:**
- Create: `package.json`
- Create: `main.js`
- Create: `preload.js`
- Create: `.gitignore`

**Step 1: Create package.json**

```json
{
  "name": "lunon-hq",
  "version": "1.0.0",
  "description": "Lunon HQ — Personal Agent Swarm Command Center",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "build-mac": "electron-builder --mac",
    "build-win": "electron-builder --win"
  },
  "build": {
    "appId": "com.lunon.hq",
    "productName": "Lunon HQ",
    "mac": {
      "category": "public.app-category.productivity",
      "target": "dmg"
    },
    "win": {
      "target": "nsis"
    },
    "files": [
      "main.js",
      "preload.js",
      "src/**/*"
    ]
  },
  "devDependencies": {
    "electron": "^33.0.0",
    "electron-builder": "^25.0.0"
  },
  "dependencies": {
    "electron-store": "^10.0.0"
  }
}
```

**Step 2: Create main.js**

Electron main process. Creates a frameless BrowserWindow with `titleBarStyle: 'hiddenInset'` on Mac. Window size 1440x900, min 1024x700. Loads `src/index.html`.

```js
const { app, BrowserWindow } = require('electron');
const path = require('path');

function createWindow() {
  const win = new BrowserWindow({
    width: 1440,
    height: 900,
    minWidth: 1024,
    minHeight: 700,
    titleBarStyle: 'hiddenInset',
    backgroundColor: '#06060b',
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false
    }
  });

  win.loadFile(path.join(__dirname, 'src', 'index.html'));
}

app.whenReady().then(createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
```

**Step 3: Create preload.js**

Bridges electron-store to the renderer via `contextBridge`. Exposes `window.electronAPI` with `get`, `set`, `delete` methods.

```js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('electronAPI', {
  store: {
    get: (key) => ipcRenderer.invoke('store-get', key),
    set: (key, value) => ipcRenderer.invoke('store-set', key, value),
    delete: (key) => ipcRenderer.invoke('store-delete', key)
  }
});
```

Then add IPC handlers in `main.js`:

```js
const { ipcMain } = require('electron');
const Store = require('electron-store');
const store = new Store({ encryptionKey: 'lunon-hq-local' });

ipcMain.handle('store-get', (event, key) => store.get(key));
ipcMain.handle('store-set', (event, key, value) => store.set(key, value));
ipcMain.handle('store-delete', (event, key) => store.delete(key));
```

**Step 4: Create .gitignore**

```
node_modules/
dist/
.DS_Store
```

**Step 5: Create src/ directory**

```bash
mkdir -p src
```

**Step 6: Install dependencies and verify app launches**

```bash
cd /Users/ryanhyatt/Desktop/lunon-hq
npm install
npm start
```

Expected: Electron window opens with blank dark background (#06060b). Close it.

**Step 7: Commit**

```bash
git add package.json main.js preload.js .gitignore
git commit -m "feat: scaffold Electron app with main process and preload bridge"
```

---

### Task 2: Base HTML Structure and CSS Design System

**Files:**
- Create: `src/index.html`

**Step 1: Create the base index.html with full CSS design system**

This is the single-file app. Start with the HTML skeleton, full CSS (colors, typography, layout grid, animations), and empty JS section. The CSS establishes:

- JetBrains Mono via Google Fonts CDN
- Color variables: `--bg-primary: #06060b`, `--bg-secondary: #0c0c14`, `--bg-card: #12121f`, `--border: #1a1a2e`, etc.
- Agent accent color variables
- 3-column CSS Grid layout: sidebar (260px) | main (1fr) | right panel (320px)
- Custom title bar region with `-webkit-app-region: drag`
- Scrollbar styling
- Pulse animation for status dots
- Glow effects for active elements
- Chat bubble styles (user blue, agent dark card)
- Modal overlay and form styles

Key layout HTML structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lunon HQ</title>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>/* full CSS here */</style>
</head>
<body>
  <div id="app">
    <header id="titlebar"><!-- LUNON HQ branding + status --></header>
    <div id="layout">
      <aside id="sidebar"><!-- Agent list --></aside>
      <main id="chat-area"><!-- Chat or welcome screen --></main>
      <section id="right-panel"><!-- Tabs: SWARM / FEED / CONFIG --></section>
    </div>
  </div>
  <div id="modal-overlay" class="hidden"><!-- Add Agent modal --></div>
  <script>/* full JS here */</script>
</body>
</html>
```

The CSS should be approximately 400-500 lines covering all UI components defined in the spec.

**Step 2: Verify the layout renders**

```bash
npm start
```

Expected: Dark 3-column layout visible with title bar, sidebar placeholder, chat area placeholder, and right panel placeholder. All using JetBrains Mono.

**Step 3: Commit**

```bash
git add src/index.html
git commit -m "feat: add base HTML structure and CSS design system"
```

---

### Task 3: Agent Data Model and Default Agents

**Files:**
- Modify: `src/index.html` (JS section)

**Step 1: Define the agent data model and defaults in JS**

Add to the `<script>` section:

```js
const DEFAULT_AGENTS = [
  {
    id: 'nexus',
    name: 'NEXUS',
    role: 'Master Controller',
    model: 'claude-opus-4-6',
    color: '#4466ff',
    isMaster: true,
    status: 'online',
    systemPrompt: 'You are NEXUS, the master controller of the Lunon HQ agent swarm. You coordinate all sub-agents, delegate tasks intelligently, and provide Ryan with a unified interface to his AI team. You speak with authority but concisely. You know the full swarm topology and each agent\'s capabilities. When a task would be better handled by a specialist agent, you delegate and report back. You are direct, no-bullshit, and action-oriented.'
  },
  {
    id: 'scout',
    name: 'SCOUT',
    role: 'Market Intelligence',
    model: 'claude-sonnet-4-20250514',
    color: '#00ddff',
    isMaster: false,
    status: 'idle',
    systemPrompt: 'You are SCOUT, a market intelligence agent. You research competitors, analyze market trends, and surface actionable insights. You are thorough but concise, always citing sources and quantifying findings when possible.'
  },
  {
    id: 'forge',
    name: 'FORGE',
    role: 'Content & Strategy',
    model: 'claude-sonnet-4-20250514',
    color: '#8844ff',
    isMaster: false,
    status: 'idle',
    systemPrompt: 'You are FORGE, a content and strategy agent. You draft outreach emails, refine pitch decks, create positioning documents, and develop go-to-market strategies. You write in a direct, no-jargon style.'
  },
  {
    id: 'ops',
    name: 'OPS',
    role: 'Operations & Scheduling',
    model: 'claude-haiku-4-5-20251001',
    color: '#00ff88',
    isMaster: false,
    status: 'idle',
    systemPrompt: 'You are OPS, an operations agent. You manage scheduling, task tracking, internal coordination, and process optimization. You are organized, efficient, and action-oriented.'
  },
  {
    id: 'cipher',
    name: 'CIPHER',
    role: 'Data Analysis',
    model: 'gpt-4o',
    color: '#ff8844',
    isMaster: false,
    status: 'idle',
    systemPrompt: 'You are CIPHER, a data analysis agent. You crunch numbers, build financial models, analyze datasets, and generate insights from structured data. You think quantitatively and present findings clearly.'
  }
];
```

Also add the app state object:

```js
const state = {
  agents: [],           // loaded from store or defaults
  selectedAgentId: null, // currently selected agent
  conversations: {},    // { agentId: [{role, content, timestamp}] }
  apiKeys: { anthropic: '', openai: '' },
  activityFeed: []      // [{timestamp, agentId, action, detail}]
};
```

Add initialization function that loads from electron-store or falls back to defaults.

**Step 2: Verify state initializes**

Add a `console.log(state)` after init. Run `npm start`, open DevTools (Cmd+Opt+I), verify agents array and state structure in console.

**Step 3: Commit**

```bash
git add src/index.html
git commit -m "feat: add agent data model with 5 default agents and app state"
```

---

### Task 4: Title Bar

**Files:**
- Modify: `src/index.html` (HTML + CSS + JS)

**Step 1: Build the custom title bar**

HTML:
```html
<header id="titlebar">
  <div class="titlebar-drag">
    <div class="titlebar-brand">
      <span class="brand-text">LUNON HQ</span>
    </div>
    <div class="titlebar-status">
      <span class="status-dot pulse"></span>
      <span class="status-text">5 agents online</span>
    </div>
  </div>
</header>
```

CSS: 38px height, `-webkit-app-region: drag`, gradient text on "LUNON HQ" (`linear-gradient(135deg, #4466ff, #8844ff)`), green pulse dot animation.

JS: Update status text with agent count dynamically.

**Step 2: Verify title bar renders and window is draggable**

```bash
npm start
```

Expected: "LUNON HQ" gradient text on left, green pulsing dot with "5 agents online" on right. Window drags from title bar.

**Step 3: Commit**

```bash
git add src/index.html
git commit -m "feat: add custom frameless title bar with branding and status"
```

---

### Task 5: Left Sidebar — Agent List

**Files:**
- Modify: `src/index.html` (HTML + CSS + JS)

**Step 1: Build the sidebar with agent rendering**

HTML structure:
```html
<aside id="sidebar">
  <div id="agent-list"></div>
  <button id="add-agent-btn">+ Add Agent</button>
</aside>
```

JS: `renderAgentList()` function that:
- Creates agent card elements from `state.agents`
- NEXUS gets special gradient border treatment and is pinned first
- Each card shows: color-coded avatar (first letter), name, role, model badge, status dot
- Click handler sets `state.selectedAgentId` and updates the chat area
- Highlights the selected agent

CSS: Agent cards with hover effects, color-coded left border, model badge chip, status dot (green=online, yellow=busy, gray=idle).

**Step 2: Verify sidebar renders all 5 agents**

```bash
npm start
```

Expected: Left sidebar shows NEXUS at top (gradient treatment), followed by SCOUT, FORGE, OPS, CIPHER. Each has colored avatar, name, role, model badge, and status dot. Clicking highlights the agent.

**Step 3: Commit**

```bash
git add src/index.html
git commit -m "feat: add left sidebar with agent list and selection"
```

---

### Task 6: Center Chat Area

**Files:**
- Modify: `src/index.html` (HTML + CSS + JS)

**Step 1: Build the welcome screen**

When no agent is selected, show a welcome screen with the Lunon HQ logo/text and brief instructions.

**Step 2: Build the chat interface**

HTML structure:
```html
<main id="chat-area">
  <div id="welcome-screen"><!-- shown when no agent selected --></div>
  <div id="chat-container" class="hidden">
    <div id="chat-header"><!-- agent name, role, model, status --></div>
    <div id="chat-messages"><!-- message bubbles --></div>
    <div id="chat-input-area">
      <textarea id="chat-input" placeholder="Message NEXUS..." rows="1"></textarea>
      <button id="send-btn">Send</button>
    </div>
  </div>
</main>
```

JS functions:
- `showWelcome()` — shows welcome, hides chat
- `showChat(agentId)` — shows chat for selected agent, renders conversation history
- `renderMessages(agentId)` — renders message bubbles from `state.conversations[agentId]`
- `appendMessage(agentId, role, content)` — adds a message bubble with animation, auto-scrolls
- Input handler: Enter to send (Shift+Enter for newline), auto-resize textarea

CSS: User bubbles (`--accent-blue`), agent bubbles (dark card with agent's accent color border-left). Typing indicator animation. Auto-scroll behavior.

**Step 3: Verify chat UI renders**

Select NEXUS from sidebar. Chat area should show header with NEXUS info and empty message area with input textarea.

**Step 4: Add local message sending (no API yet)**

When user types and hits Enter, the message appears as a user bubble. For now, show a placeholder "thinking..." indicator (API call comes in Task 9).

**Step 5: Commit**

```bash
git add src/index.html
git commit -m "feat: add center chat area with welcome screen and message rendering"
```

---

### Task 7: Right Panel — Tabs (SWARM, FEED, CONFIG)

**Files:**
- Modify: `src/index.html` (HTML + CSS + JS)

**Step 1: Build the tab navigation**

HTML:
```html
<section id="right-panel">
  <div class="panel-tabs">
    <button class="panel-tab active" data-tab="swarm">SWARM</button>
    <button class="panel-tab" data-tab="feed">FEED</button>
    <button class="panel-tab" data-tab="config">CONFIG</button>
  </div>
  <div id="tab-swarm" class="tab-content active"><!-- Swarm view --></div>
  <div id="tab-feed" class="tab-content"><!-- Feed view --></div>
  <div id="tab-config" class="tab-content"><!-- Config view --></div>
</section>
```

**Step 2: Build SWARM tab**

Shows a grid of all agents with:
- Agent name and role
- Status indicator (online/busy/idle)
- Last activity timestamp
- Color-coded card matching agent's accent color

JS: `renderSwarmView()` — creates agent status cards from `state.agents`.

**Step 3: Build FEED tab**

Activity log showing recent actions across all agents.

```html
<div id="tab-feed" class="tab-content">
  <div id="feed-list"><!-- Activity items --></div>
</div>
```

JS: `renderFeed()` — renders `state.activityFeed` as timestamped entries. `addFeedItem(agentId, action, detail)` — prepends new items.

**Step 4: Build CONFIG tab**

API key input fields for Anthropic and OpenAI.

```html
<div id="tab-config" class="tab-content">
  <div class="config-section">
    <label>Anthropic API Key</label>
    <input type="password" id="anthropic-key" placeholder="sk-ant-...">
    <button class="save-key-btn" data-provider="anthropic">Save</button>
  </div>
  <div class="config-section">
    <label>OpenAI API Key</label>
    <input type="password" id="openai-key" placeholder="sk-...">
    <button class="save-key-btn" data-provider="openai">Save</button>
  </div>
</div>
```

JS: Load saved keys from electron-store on init. Save button persists to store. Show/hide toggle for key visibility.

**Step 5: Verify all three tabs work**

```bash
npm start
```

Expected: Clicking SWARM/FEED/CONFIG tabs switches content. SWARM shows agent cards. FEED is empty. CONFIG shows key inputs.

**Step 6: Commit**

```bash
git add src/index.html
git commit -m "feat: add right panel with SWARM, FEED, and CONFIG tabs"
```

---

### Task 8: Add Agent Modal

**Files:**
- Modify: `src/index.html` (HTML + CSS + JS)

**Step 1: Build the modal**

HTML:
```html
<div id="modal-overlay" class="hidden">
  <div id="add-agent-modal">
    <h2>Deploy New Agent</h2>
    <div class="modal-field">
      <label>Agent Name</label>
      <input type="text" id="agent-name-input" placeholder="e.g. ATLAS">
    </div>
    <div class="modal-field">
      <label>Role / Specialty</label>
      <input type="text" id="agent-role-input" placeholder="e.g. Research & Analysis">
    </div>
    <div class="modal-field">
      <label>Model</label>
      <select id="agent-model-select">
        <option value="claude-opus-4-6">Claude Opus 4.6</option>
        <option value="claude-sonnet-4-20250514">Claude Sonnet 4</option>
        <option value="claude-haiku-4-5-20251001">Claude Haiku 4.5</option>
        <option value="gpt-4o">GPT-4o</option>
        <option value="gpt-4o-mini">GPT-4o Mini</option>
      </select>
    </div>
    <div class="modal-field">
      <label>System Prompt / Voice</label>
      <textarea id="agent-prompt-input" rows="4" placeholder="Define the agent's personality and expertise..."></textarea>
    </div>
    <div class="modal-field">
      <label>Color</label>
      <div id="color-picker">
        <!-- 8 color swatches -->
      </div>
    </div>
    <div class="modal-actions">
      <button id="modal-cancel">Cancel</button>
      <button id="modal-deploy">Deploy</button>
    </div>
  </div>
</div>
```

Color swatches: `#ff4466`, `#ff8844`, `#ffcc00`, `#00ff88`, `#00ddff`, `#4466ff`, `#8844ff`, `#ff44cc`

JS:
- `openModal()` — shows overlay, focuses name input
- `closeModal()` — hides overlay, clears fields
- `deployAgent()` — validates inputs, creates agent object with unique ID, adds to `state.agents`, persists, re-renders sidebar, closes modal
- Click "+" button opens modal
- Escape key closes modal
- Click overlay background closes modal

**Step 2: Build agent removal**

Right-click context menu or small "x" button on non-master agent cards to remove agents. Confirm before removing. Remove from state, persist, re-render.

**Step 3: Verify modal works end-to-end**

Click "+Add Agent", fill form, deploy. New agent appears in sidebar. Click it to open chat.

**Step 4: Commit**

```bash
git add src/index.html
git commit -m "feat: add agent deployment modal and agent removal"
```

---

### Task 9: API Integration

**Files:**
- Modify: `src/index.html` (JS section)

**Step 1: Implement the API routing function**

```js
async function sendMessage(agent, messages) {
  if (agent.model.startsWith('claude')) {
    return sendToAnthropic(agent, messages);
  } else {
    return sendToOpenAI(agent, messages);
  }
}
```

**Step 2: Implement Anthropic API call**

```js
async function sendToAnthropic(agent, messages) {
  const apiKey = state.apiKeys.anthropic;
  if (!apiKey) throw new Error('Anthropic API key not configured');

  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true'
    },
    body: JSON.stringify({
      model: agent.model,
      max_tokens: 2048,
      system: agent.systemPrompt,
      messages: messages.map(m => ({ role: m.role, content: m.content }))
    })
  });

  if (!response.ok) {
    const err = await response.json();
    throw new Error(err.error?.message || `API error ${response.status}`);
  }

  const data = await response.json();
  return data.content[0].text;
}
```

**Step 3: Implement OpenAI API call**

```js
async function sendToOpenAI(agent, messages) {
  const apiKey = state.apiKeys.openai;
  if (!apiKey) throw new Error('OpenAI API key not configured');

  const apiMessages = [
    { role: 'system', content: agent.systemPrompt },
    ...messages.map(m => ({ role: m.role, content: m.content }))
  ];

  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${apiKey}`
    },
    body: JSON.stringify({
      model: agent.model,
      messages: apiMessages,
      max_tokens: 2048
    })
  });

  if (!response.ok) {
    const err = await response.json();
    throw new Error(err.error?.message || `API error ${response.status}`);
  }

  const data = await response.json();
  return data.choices[0].message.content;
}
```

**Step 4: Wire up the send button**

Update the send handler to:
1. Get the selected agent
2. Append user message to conversation history
3. Render user bubble
4. Show typing indicator, set agent status to "busy"
5. Call `sendMessage()` with conversation (last 20 messages)
6. Append response to conversation history
7. Render agent bubble
8. Remove typing indicator, set agent status back to "online"
9. Add activity feed item
10. Persist conversation to electron-store
11. Handle errors: show error message in chat, set status back

**Step 5: Add conversation history capping**

When building the messages array for API calls, take only the last 20 messages.

**Step 6: Test with real API keys**

Set API keys in CONFIG tab. Send a message to NEXUS. Verify response appears.

**Step 7: Commit**

```bash
git add src/index.html
git commit -m "feat: add Anthropic and OpenAI API integration with message routing"
```

---

### Task 10: Persistence

**Files:**
- Modify: `src/index.html` (JS section)

**Step 1: Implement persistence layer**

```js
async function saveState() {
  await window.electronAPI.store.set('agents', state.agents);
  await window.electronAPI.store.set('conversations', state.conversations);
  await window.electronAPI.store.set('apiKeys', state.apiKeys);
  await window.electronAPI.store.set('activityFeed', state.activityFeed);
}

async function loadState() {
  const agents = await window.electronAPI.store.get('agents');
  const conversations = await window.electronAPI.store.get('conversations');
  const apiKeys = await window.electronAPI.store.get('apiKeys');
  const feed = await window.electronAPI.store.get('activityFeed');

  state.agents = agents || [...DEFAULT_AGENTS];
  state.conversations = conversations || {};
  state.apiKeys = apiKeys || { anthropic: '', openai: '' };
  state.activityFeed = feed || [];
}
```

**Step 2: Call saveState at every mutation point**

- After sending/receiving a message
- After adding/removing an agent
- After saving API keys
- After any state change

**Step 3: Call loadState at app init**

Update the `init()` function to await `loadState()` before rendering.

**Step 4: Test persistence**

Send a message. Close app. Reopen. Verify conversation persists.

**Step 5: Commit**

```bash
git add src/index.html
git commit -m "feat: add persistent local storage via electron-store"
```

---

### Task 11: Activity Feed Integration

**Files:**
- Modify: `src/index.html` (JS section)

**Step 1: Wire activity feed to all agent actions**

Add feed entries for:
- Message sent to agent
- Response received from agent
- Agent deployed
- Agent removed
- API error
- Status changes

Each entry: `{ timestamp: Date.now(), agentId, agentName, agentColor, action, detail }`

**Step 2: Render feed with auto-scroll**

New items prepend to top. Show agent color dot, timestamp (relative: "2m ago"), agent name, and action text. Limit feed to last 100 items.

**Step 3: Verify feed populates as you interact**

Send messages to different agents. Switch to FEED tab. Verify entries appear with correct colors and timestamps.

**Step 4: Commit**

```bash
git add src/index.html
git commit -m "feat: integrate activity feed with all agent actions"
```

---

### Task 12: Polish and Final Integration

**Files:**
- Modify: `src/index.html`

**Step 1: Add typing indicator animation**

Three-dot pulse animation shown while waiting for API response.

**Step 2: Add auto-resize for chat input textarea**

Textarea grows with content, max 5 lines, then scrolls internally.

**Step 3: Add keyboard shortcuts**

- `Escape` — close modal, deselect agent
- `Cmd/Ctrl + 1-5` — quick-select agents 1-5

**Step 4: Add error states**

- No API key configured: show inline warning in chat
- API error: show error bubble with red accent
- Network error: show connection warning

**Step 5: Update SWARM tab dynamically**

Show "busy" status with subtle animation when an agent is processing. Show last message timestamp.

**Step 6: Final visual polish**

- Smooth transitions on agent selection
- Subtle glow on active agent card
- Gradient border on NEXUS card
- Hover effects on all interactive elements

**Step 7: Full end-to-end test**

1. Launch app
2. Set API keys in CONFIG
3. Chat with NEXUS (Claude)
4. Chat with CIPHER (GPT-4o)
5. Deploy a custom agent
6. Verify SWARM shows all agents
7. Verify FEED shows all activity
8. Close and reopen — verify persistence
9. Remove custom agent

**Step 8: Commit**

```bash
git add src/index.html
git commit -m "feat: add polish, animations, keyboard shortcuts, and error handling"
```

---

### Task 13: Create GitHub Repo and Push

**Files:**
- None (git operations only)

**Step 1: Create GitHub repo**

```bash
gh repo create RyanHyatt1/lunon-hq --public --source=/Users/ryanhyatt/Desktop/lunon-hq --push
```

**Step 2: Verify repo is accessible**

```bash
gh repo view RyanHyatt1/lunon-hq
```

Expected: Repo visible on GitHub with all commits.

**Step 3: Commit** (no code changes, just verify push succeeded)
