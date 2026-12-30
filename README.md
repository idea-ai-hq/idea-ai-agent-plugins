# idea.ai Agent Plugins

Connect your AI coding agent to idea.ai's hosted MCP server and generate and edit images, video, music, voice-over and 3D with leading AI models, billed to your idea.ai coins.

This repository contains plugin configuration, skills and documentation for Cursor, Grok Build, Gemini CLI and Antigravity. It does not include the hosted server or the idea.ai application.

## Requirements

- An idea.ai account with a paid Studio subscription (Studio AI, Studio Unlimited, Team or a Team seat; trials do not count). Every tool requires it.
- Network access to `https://mcp.idea.ai/mcp` and its sign-in service.

**Generation spends idea.ai coins.** Check your balance and the operation's cost (`quote_cost`) before approving a generation tool call.

## Install

### Cursor

Install **idea.ai** from the Cursor Marketplace, then follow Cursor's prompt to sign in.

To install from a local checkout:

1. Clone this repository.
2. In Cursor, open **Customize**, choose **Add Marketplace → Import from Disk**, and select the repository folder.
3. Search for `idea.ai` in the Marketplace and choose **Add**.
4. Run **Developer: Reload Window**.

### Grok Build

Once listed in the marketplace:

```bash
grok plugin install idea-ai --trust
```

Or add the MCP server directly:

```bash
grok mcp add --transport http idea-ai https://mcp.idea.ai/mcp
```

Sign in via `/mcps`, then press `i` on the idea-ai server to authenticate.

### Gemini CLI

```bash
gemini extensions install https://github.com/idea-ai-hq/idea-ai-agent-plugins
```

Sign in with `/mcp auth idea-ai` when prompted.

### Antigravity

```bash
agy plugin install https://github.com/idea-ai-hq/idea-ai-agent-plugins
```

Sign in via `/mcp`, then Authenticate on idea-ai.

## Sign in

The plugin connects to `https://mcp.idea.ai/mcp` using OAuth. On first connect, the client opens the idea.ai sign-in in your browser. The plugin contains no API keys, tokens or secrets.

## Skills

| Skill | Description |
| --- | --- |
| `idea-ai-generate` | General-purpose media generation: images, video, audio, text extraction. |
| `idea-ai-3d` | General 3D model creation and manipulation: create, rig, animate, remesh, retexture. |
| `idea-ai-project-assets` | Hero images, placeholders, OG/social images for web projects. |
| `idea-ai-app-icons` | App icons, favicons, and SVG logos with all required sizes. |
| `idea-ai-game-assets` | Router to specialized game asset skills. |
| `idea-ai-game-sfx` | Sound effect packs: UI clicks, jump, hit, death, pickups. |
| `idea-ai-game-music` | Looping background tracks: menu, level, boss, victory. |
| `idea-ai-character-voices` | NPC dialogue and voice lines from scripts. |
| `idea-ai-ambience` | Environment loops: forest, rain, city, dungeon. |
| `idea-ai-textures` | Tileable game textures at power-of-two sizes. |
| `idea-ai-3d-game-ready` | Optimized 3D models with poly budgets, rigging, animation. |
| `idea-ai-trailer` | Promo/demo video clips with voice-over and music. |
| `idea-ai-3d-printing` | Decorative prints: figurines, miniatures, sculptures. |
| `idea-ai-functional-3d-print` | Functional parts: brackets, mounts, enclosures, adapters. |
| `idea-ai-3d-web-ar` | Lightweight models for Three.js, model-viewer, and AR. |

## Troubleshooting

- **Plugin missing:** Reload your client and check that your organization allows marketplace plugins.
- **Needs authentication:** Authenticate the idea.ai MCP server from your client and finish the browser sign-in.
- **`paid_subscription_required`:** The account has no paid Studio subscription. Subscribe at https://www.idea.ai, then retry.
- **Generation rejected:** Check your account, your coin balance and the error message. Don't automatically retry an operation that may cost coins.

## Privacy and terms

Prompts and tool arguments you send through MCP go to the hosted idea.ai service.

- [Privacy policy](https://www.idea.ai/p/privacy-policy)
- [Terms of service](https://www.idea.ai/p/terms-of-service)

## License

The plugin configuration, skills and documentation are released under the [MIT license](LICENSE), copyright 2026 Creative Fabrica B.V. The license does not cover the hosted service. The idea.ai name and the logo in `assets/logo.svg` are trademarks of Creative Fabrica B.V. and are not licensed under MIT.

## Support

For help with the idea.ai plugins, contact [hi@idea.ai](mailto:hi@idea.ai).
