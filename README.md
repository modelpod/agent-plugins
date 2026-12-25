# ModelPod for AI assistants

Turn Claude, Claude Code, ChatGPT, Codex, Cursor, Grok, and OpenClaw into an all-in-one multimodal creative studio — photoreal images, native transparent RGBA assets, 4K videos, 480p Draft-to-1080p renders, talking avatars, and voiceovers backed by persistent **Assets**, **Characters**, and **Brand Kits** through one ModelPod account.

This repository is a **plugin marketplace**: it holds the multi-host manifests and workflow skills that connect an assistant to ModelPod's remote MCP server. There is no runtime code here; all 14 tools run on the server.

## Install

### Claude Code

```bash
claude plugin marketplace add modelpod/agent-plugins
claude plugin install modelpod@modelpod-agent-plugins
```

Then run `/mcp`, select **modelpod**, and sign in with the browser.

### Claude web / Desktop

Add a custom connector with the URL `https://app.modelpod.ai/mcp` (Customize → Connectors), sign in, and start a new chat. The skills in this repo are optional there; ModelPod also exposes all 10 workflows as native MCP Prompts.

### ChatGPT

Add a custom connector with the URL `https://app.modelpod.ai/mcp/chatgpt` (Settings → Connectors → Advanced, developer mode), sign in, then start a chat. The `/mcp/chatgpt` surface keeps external redirect and billing links out of the conversation.

### Codex

```bash
codex plugin marketplace add modelpod/agent-plugins
codex plugin add modelpod@modelpod-agent-plugins
```

Or register the server directly:

```bash
codex mcp add modelpod --url https://app.modelpod.ai/mcp
codex mcp login modelpod
```

### Cursor

Add the server to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (all projects):

```json
{ "mcpServers": { "modelpod": { "url": "https://app.modelpod.ai/mcp" } } }
```

Then open Settings → MCP, click **modelpod**, and sign in. Cursor completes OAuth 2.1 PKCE in the app; no client ID to paste.

### Grok

At `grok.com` → Settings → Connectors → **New connector → Custom**, paste `https://app.modelpod.ai/mcp` and sign in. Grok Bot accepts remote MCP servers only.

### OpenClaw

```bash
openclaw mcp set modelpod '{"url":"https://app.modelpod.ai/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login modelpod
```

### Any MCP client

```json
{ "mcpServers": { "modelpod": { "type": "http", "url": "https://app.modelpod.ai/mcp" } } }
```

OAuth 2.1 with PKCE (`S256`) and Dynamic Client Registration (RFC 7591); scopes `profile email`. Metadata: `https://app.modelpod.ai/.well-known/oauth-authorization-server`.

## What you get (14 MCP tools)

### Multimodal generation & editing

| Tool | Purpose |
| --- | --- |
| `create_image` | Photoreal images, posters, product shots, or native transparent RGBA PNGs → `job_id` |
| `edit_image` | Local retouching, background replacement, compositing, or layer decomposition by `asset_id` / URL → `job_id` |
| `create_video` | Text / image / multi-reference video (`fast`, `cinema`, `long`, `draft`, up to 4K) → `job_id` |
| `promote_video_draft` | Upgrade an approved 480p Kling 4.5 draft clip to final 1080p render → `job_id` |
| `generate_voiceover` | Multilingual speech synthesis (TTS) and audio/subtitle transcription (STT) |
| `create_talking_avatar` | 1080p/2K lip-synced UGC talking-avatar videos from portrait + script or audio → `job_id` |

### Transparent pricing, polling & discovery

| Tool | Purpose |
| --- | --- |
| `estimate_credits` | Preview exact credits & USD equivalent and verify `can_afford` before spending |
| `check_job` | Poll async jobs until `completed` or `failed`; auto-saves `asset_id`s and refunds failed jobs |
| `list_capabilities` | Inspect live public SFW Studio products, variants, resolutions, and credit rates |

### Persistent creative memory

| Tool | Purpose |
| --- | --- |
| `search_assets` | Recall past images, videos, and voiceovers across conversations by keyword, type, tag, or date |
| `save_character` | Save a reusable character, mascot, or product card (up to 10 reference assets + default voice) |
| `list_characters` | List saved characters/products and current plan slot usage |
| `save_brand_kit` | Save brand HEX palette, typography mood, logo `asset_id`, style guidelines, and negative rules |
| `get_brand_kit` | Load the default or specified Brand Kit before generating on-brand visuals |

Live setup & docs: `https://www.modelpod.ai/connect`. Pricing: `https://www.modelpod.ai/pricing`.

## Skills (10)

| Skill | Category | When it activates |
| --- | --- | --- |
| `modelpod` | core | Complete reference & operating rules for all 14 ModelPod MCP tools |
| `ecommerce-product-video-ad` | ecommerce | Product photo → Brand Kit visual → 480p draft → 1080p promo video + voiceover |
| `product-listing-studio` | ecommerce | Saved SKU product card + Brand Kit → 4-shot e-commerce listing gallery |
| `ugc-talking-ad` | ecommerce | Persistent presenter Character → HeyGen Avatar 6 spokesperson ad + Whisper STT captions |
| `consistent-character-series` | creators | Saved Character + multi-scene keyframes + Seedance 2.6 R2V episodic storyboards |
| `draft-to-cinema-reel` | creators | 480p Kling 4.5 draft motion validation → one-click `promote_video_draft` to 1080p |
| `multilingual-voiceover-storyboard` | creators | Narrated short-form storyboards with PixVerse V7, multilingual TTS, and STT subtitles |
| `transparent-ui-asset-pack` | developers | Native transparent RGBA PNG icons, stickers, sprites, and multi-layer decomposition |
| `brand-visual-identity-kit` | developers | Save a persistent Brand Kit and generate cohesive OG cards, banners, and launch posters |
| `product-launch-promo-reel` | developers | App/SaaS hero staging → 480p draft → 1080p launch teaser + founder voiceover |

> Prefer installing standalone skills only? See `https://github.com/modelpod/skills` (`npx skills add modelpod/skills`).

## Layout

```text
server.json                          Official MCP Registry entry (published on tag)
.claude-plugin/marketplace.json      Claude Code / Claude web marketplace manifest
.agents/plugins/marketplace.json     Codex marketplace manifest
.cursor-plugin/marketplace.json      Cursor + Grok Bot marketplace manifest
modelpod/                            ← the plugin; also the OpenAI ZIP root
  plugin.json                        Portable manifest (agent-plugins.org) + OpenAI listing & review cases
  mcp.json                           MCP server entry for Cursor / Codex (general /mcp)
  .mcp.json                          MCP server entry for Claude Code
  .claude-plugin/plugin.json         Claude plugin manifest
  .cursor-plugin/plugin.json         Cursor / Grok Bot plugin manifest
  openclaw.plugin.json               OpenClaw plugin manifest (server + 10 skills)
  assets/logo.png                    Plugin icon (512×512 PNG)
  skills/                            10 skills (see above)
openai/
  mcp.json                           ChatGPT surface: /mcp/chatgpt + OAuth DCR declaration; overlaid into the ZIP
  plugin.openai.json                 ChatGPT overlay for the OpenAI plugin directory
  assets/logo.png                    Validated icon packaged into the OpenAI ZIP
  SUBMISSION.md                      OpenAI portal submission checklist
scripts/
  build-openai-zip.mjs               Validate against portal rules, then write dist/modelpod-<version>.zip
  check-versions.mjs                 Fail if any manifest's version drifts
```

Every manifest above points at the same remote server. The host decides which file it reads; nothing here runs locally.

## Publish to the OpenAI plugin directory

The directory is shared by ChatGPT and Codex, and takes one ZIP:

```bash
node scripts/build-openai-zip.mjs          # dist/modelpod-0.1.0.zip
node scripts/build-openai-zip.mjs --check  # validate only
```

The script stages `plugin.json`, `skills/`, `assets/` from `modelpod/` (with `openai/plugin.openai.json` and `openai/assets/` overlaid) and `openai/mcp.json` as the ZIP's `mcp.json`, and refuses to build when a portal rule would reject the upload.

What the portal then needs from the server side, in order:

1. **Dynamic client registration on.** `OAUTH_DCR_ENABLED=true` so `/.well-known/oauth-authorization-server` advertises `registration_endpoint`.
2. **Domain verification.** Serve the token the portal shows as plain text at `https://app.modelpod.ai/.well-known/openai-apps-challenge`.
3. **Connect and scan.** Under *MCPs* → *Connect*, sign in with a reviewer account; the portal scans the 14 tools and reports findings.
4. **Demo recording.** Set `OPENAI_DEMO_RECORDING_URL` (or `local/submission/openai-private.json`) before building the final submission ZIP.

## Versioning

One version string across all eight manifests (including `server.json`); `node scripts/check-versions.mjs` fails on drift. Bump together before tagging. CI runs that check plus `claude plugin validate` for the Claude layout, the OpenAI portal checks, and `mcp-publisher validate` against the live registry schema.

## Publish to the official MCP Registry

`server.json` lists ModelPod at `ai.modelpod/mcp` as a remote-only `streamable-http` server pointing at `https://app.modelpod.ai/mcp`.

Pushing a tag publishes it via `.github/workflows/publish-mcp.yml`:

```bash
# version in server.json and every manifest must equal the tag
git tag v0.1.0 && git push origin v0.1.0
```

### One-time setup

1. **Apex TXT record** on `modelpod.ai`:

   ```text
   modelpod.ai. IN TXT "v=MCPv1; k=ed25519; p=<public key>"
   ```

   Generate the key pair locally (kept out of git via `.gitignore`):

   ```bash
   openssl genpkey -algorithm Ed25519 -out key.pem
   # public key → the TXT record
   openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64
   # private key, 64 hex chars → the MCP_PRIVATE_KEY repository secret
   openssl pkey -in key.pem -noout -text \
     | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n'
   ```

2. **`MCP_PRIVATE_KEY` repository secret** — the 64-character hex string above.

Local validation (no credentials needed):

```bash
mcp-publisher validate
```

Verify after publishing:

```bash
curl "https://registry.modelcontextprotocol.io/v0.1/servers/ai.modelpod%2Fmcp/versions/latest"
```

## Pricing & Legal

Credits-based (pay-as-you-go or subscription); failed upstream jobs are refunded automatically.

- [Pricing](https://www.modelpod.ai/pricing)
- [Privacy Policy](https://www.modelpod.ai/privacy)
- [Terms of Service](https://www.modelpod.ai/terms)

## License

Apache-2.0
