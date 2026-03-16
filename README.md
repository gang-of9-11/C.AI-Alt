# CharaLink

A fully local, single-file Character AI alternative. No backend, no account, no tracking. Just open the HTML file in a browser and start chatting with AI characters you build yourself.

---

## Features

### Characters
- Create characters with name, avatar (emoji or image URL), personality, backstory, scenario, mood archetype, and accent color
- **First Message** — auto-sent when a chat opens for the first time
- **Conversation Starters** — clickable chips shown in an empty chat
- **Example Dialogue** — helps the AI nail the character's voice
- **NSFW toggle** — unlocks adult content per character
- **AI Autofill** — type a character name (e.g. *"Makima from Chainsaw Man"*) and the AI fills in all fields using canon info. You pick which model to use. Does not auto-save — review and click Save yourself
- **8 built-in templates** — Aria, Luna, Victor, Ember, Kael, Hana, Sage, Nova
- Import/export individual characters as `.json`

### Chat
- Streaming responses with a stop button
- **Message actions** (appear below each message on hover): Star, Edit, Copy, Regen, Bias, Delete
- **Edit any message** — both user and character messages. Editing a user message gives you "Save & Regen" (trims history and regenerates) or "Save Only"
- **Regenerate** — reruns the last character response
- **Bias button** — per-message directive telling the AI how the character should react. Saved to that message, injected invisibly into context at generation time. e.g. *"get jealous and defensive"*, *"pretend not to care but clearly does"*
- **Star messages** — bookmarks with a dedicated viewer
- **Search** — live search across the chat, highlight + navigate results
- **Per-chat background** — set an image URL with adjustable blur and darkness overlay, saved per character
- **Character Notes** — private freeform notepad per character, never sent to the AI
- **Export chat** — saves full conversation as a Markdown file
- **View System Prompt** — see exactly what gets sent to the model

### Models
- Multiple named model configs, each with its own provider, API key, and model
- Assign any config to any character's chat — change it anytime via the chip in the top bar
- **10 supported providers:**

| Provider | Notes |
|---|---|
| OpenRouter | Default. Access to 300+ models from all providers |
| OpenAI | Direct access. GPT-4o, o1, o3, o4 series |
| Anthropic | Claude 3.5, 3.7, 4 series. Hardcoded model list |
| Google Gemini | Fetches live model list from Google's API |
| Groq | Fast inference. Llama, Mixtral, Gemma |
| xAI | Grok models |
| Together AI | Large open-source model selection |
| Fireworks AI | Fast open-source inference |
| Cerebras | Extremely fast inference |
| Ollama | Local models. No API key — just a base URL |

### Settings
- Temperature, max tokens, context window size (how many past messages get sent)
- Display name and avatar for yourself
- **User Persona** — brief self-description injected into the system prompt so characters know who they're talking to
- Export All Data — full JSON backup including all chats, notes, starred messages, and API keys
- Import All Data — restores a full backup with a three-option warning popup (Cancel / Overwrite / Export First Then Overwrite)

### Other
- Voice input (Web Speech API — hides itself if unsupported)
- Text-to-speech for character responses
- Full dark theme, Material You-inspired UI
- Per-character accent color changes the UI for that chat

---

## Getting Started

1. Download `charalink.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. Go to **Settings → Models** and edit the Main config with your API key and a model
4. Hit **+ New Character** or pick a template
5. Start chatting

No installation. No server. No dependencies. Nothing to install.

---

## Providers & API Keys

| Provider | Key URL |
|---|---|
| OpenRouter | https://openrouter.ai/keys |
| OpenAI | https://platform.openai.com/api-keys |
| Anthropic | https://console.anthropic.com |
| Google Gemini | https://aistudio.google.com/app/apikey |
| Groq | https://console.groq.com/keys |
| xAI | https://console.x.ai |
| Together AI | https://api.together.ai/settings/api-keys |
| Fireworks AI | https://fireworks.ai/account/api-keys |
| Cerebras | https://cloud.cerebras.ai |
| Ollama | No key needed — run Ollama locally at `http://localhost:11434` |

---

## Ollama Setup

1. Install [Ollama](https://ollama.ai)
2. Pull a model: `ollama pull llama3.2` (or any model)
3. In CharaLink, add a model config → Provider: Ollama → Base URL: `http://localhost:11434`
4. Click Load Models — your installed models appear
5. If accessing from a different device on LAN, use your machine's local IP instead of localhost

> Ollama's default config only allows requests from localhost. To use it from another device or browser context, you may need to set `OLLAMA_ORIGINS=*` in your environment.

---

## Data & Privacy

Everything — characters, chats, API keys, settings — is stored in your browser's `localStorage`. Nothing is sent anywhere except the direct API calls to whichever provider you configure.

Clearing your browser data or using incognito will wipe everything. Use **Export All Data** regularly to back up.

---

## AI Autofill

The autofill feature asks an AI to generate character details based on a description you provide. It uses whichever model config you select in the dropdown.

- Works best with GPT-4o, Claude Sonnet, or Gemini 1.5 Pro
- Fills: name, emoji avatar, mood, personality, backstory, scenario, first message, conversation starters, example dialogue
- Does **not** find or fill images
- Does **not** auto-save — you still have to click Save yourself

---

## Bias

The Bias button on each message lets you write a director's note for the AI — telling the character how to react to that specific message.

Examples:
- *"get flustered and change the subject"*
- *"respond with cold indifference but be clearly affected"*
- *"be threatening but controlled"*
- *"laugh it off but secretly be hurt"*

The bias is saved to that message and injected silently into the conversation context every time the AI generates from that point. It doesn't appear in the chat UI — only in what gets sent to the model.

---

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Send message | Send button (Enter = new line) |
| Save edited message | Ctrl/Cmd + Enter |
| Cancel edit | Escape |
| Close search | Escape |
| Next search result | Enter |
| Previous search result | Shift + Enter |

---

## Tech

- Single `.html` file — inline CSS and JS, no build tools, no frameworks, no external dependencies except Google Fonts
- Vanilla JS only
- All data in `localStorage`
- Streaming via `fetch` + `ReadableStream` (SSE)
- Works by just opening the file — no server required
