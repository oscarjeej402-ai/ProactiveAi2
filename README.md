# Proactive AI — standalone web version (GitHub Pages)

The full Proactive AI app running entirely in the browser. No PC, no Ollama, no tunnel.
Replies come from free AI APIs you add in the **Api** tab (the tab right before Settings); when one hits its limit
the next one takes over automatically.

## Put it online (5 minutes)
1. On github.com click **New repository** (public), e.g. `proactive-ai`.
2. Click **uploading an existing file**, drag in everything from this folder (`index.html` must be at the top level), commit.
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/proactive-ai/`.
5. Open it → **api** tab → add a provider, paste a free key, press **Test**.

Free keys: Groq https://console.groq.com/keys · Cerebras https://cloud.cerebras.ai/ · Google Gemini https://aistudio.google.com/apikey ·
OpenRouter https://openrouter.ai/keys (models ending in `:free`) · Mistral https://console.mistral.ai/api-keys ·
GitHub Models https://github.com/settings/personal-access-tokens · NVIDIA https://build.nvidia.com/ ·
SambaNova https://cloud.sambanova.ai/apis · Cloudflare https://dash.cloudflare.com/profile/api-tokens · Hugging Face https://huggingface.co/settings/tokens

## Important
- **Keys are never in the repo.** You paste them in the Api tab; they are stored in *your* browser (IndexedDB) and sent only to the
  service they belong to. Never commit a key to GitHub. Each device/browser needs its own keys.
- **CORS:** a website can only call services that allow it. Groq, Gemini and OpenRouter work; Cerebras, Mistral and Hugging Face
  should; GitHub Models, NVIDIA, SambaNova and Cloudflare are often blocked by the browser. **Test** tells you which. Add several.
- **All your data** (chats, memory, agents, skills, settings, keys) lives in this browser. Clearing site data erases it.
- Free tiers change often; use **Load models** in the Api tab to see which models a key can use today.

## What differs from the desktop app
- No real PC control (no shell, screenshots, mouse/keyboard). A website cannot do that.
- "Give the AI a browser workspace" replaces PC access: the AI gets a private virtual folder (`/home/user/...`) with
  read/write/list tools, and `run_command` runs **JavaScript in a sandbox** (not a shell).
- Web search covers DuckDuckGo instant answers + Wikipedia; `fetch_url` reads a page directly, or through the
  r.jina.ai reader when the site blocks browsers (that service then sees the URL).
- Check-ins and scheduled tasks only run while the tab is open.

## Rebuild from the desktop sources
`node web-build/build-web.js` (in the full project) regenerates this folder from `ProactiveAI/src`.
