# idea.ai MCP plugin for Cursor and Grok Build

Connect your agent to idea.ai's hosted MCP server and generate and edit images, video, music, voice-over and 3D with leading AI models, billed to your idea.ai coins.

This package contains only connection configuration, skills and documentation. It does not include the hosted server or the idea.ai application.

## Requirements

- A supported client with plugin support (Grok Build, or Cursor).
- An idea.ai account with a paid Studio subscription (Studio AI, Studio Unlimited, Team or a Team seat; trials do not count). Every tool, including read-only ones, requires it.
- Network access to `https://mcp.idea.ai/mcp` and its sign-in service.

**Generation spends idea.ai coins.** Check your balance and the operation's cost (`quote_cost`) before approving a generation tool call. Installing the plugin does not grant service access or coins.

## Install in Grok Build

Once listed, open `/marketplace` in Grok Build, search for **idea.ai**, and press `i` to install. Or from a terminal:

```bash
grok plugin install idea-ai --trust
```

To try a local checkout before it is listed:

```bash
grok --plugin-dir /path/to/idea-ai-cursor-grok-plugin
```

## Install in Cursor

Install **idea.ai** from the Cursor Marketplace, then follow Cursor's prompt to sign in.

To install from a local checkout instead:

1. Clone this repository.
2. In Cursor, open **Customize**, choose **Add Marketplace → Import from Disk**, and select the repository folder (the one containing `.cursor-plugin/marketplace.json`).
3. Search for `idea.ai` in the Marketplace and choose **Add**.
4. Run **Developer: Reload Window**.

## Sign in

The plugin connects to:

| Endpoint | URL |
| --- | --- |
| MCP server | `https://mcp.idea.ai/mcp` |

Sign-in uses OAuth. On first connect, the client opens the idea.ai sign-in in your browser; sign in with your idea.ai account. In Grok Build's terminal UI you can also open `/mcps` and press `i` on the idea.ai server to authenticate. The plugin contains no API keys, tokens or secrets, and none are needed. Don't paste credentials into chat.

## What you get

- **MCP server** `idea-ai` at `https://mcp.idea.ai/mcp` (Streamable HTTP, OAuth).

### Skills

#### General purpose
| Skill | Description |
| --- | --- |
| `idea-ai-generate` | General-purpose media generation: images, video, audio, text extraction. |
| `idea-ai-3d` | General 3D model creation and manipulation: create, rig, animate, remesh, retexture. |

#### Web development
| Skill | Description |
| --- | --- |
| `idea-ai-project-assets` | Hero images, placeholders, OG/social images for web projects. |
| `idea-ai-app-icons` | App icons, favicons, and SVG logos with all required sizes. |

#### Game development
| Skill | Description |
| --- | --- |
| `idea-ai-game-assets` | Router to specialized game asset skills below. |
| `idea-ai-game-sfx` | Sound effect packs: UI clicks, jump, hit, death, pickups. |
| `idea-ai-game-music` | Looping background tracks: menu, level, boss, victory. |
| `idea-ai-character-voices` | NPC dialogue and voice lines from scripts. |
| `idea-ai-ambience` | Environment loops: forest, rain, city, dungeon. |
| `idea-ai-textures` | Tileable game textures at power-of-two sizes. |
| `idea-ai-3d-game-ready` | Optimized 3D models with poly budgets, rigging, animation. |
| `idea-ai-trailer` | Promo/demo video clips with voice-over and music. |

#### 3D printing
| Skill | Description |
| --- | --- |
| `idea-ai-3d-printing` | Decorative prints: figurines, miniatures, sculptures. |
| `idea-ai-functional-3d-print` | Functional parts: brackets, mounts, enclosures, adapters. |

#### Web/AR 3D
| Skill | Description |
| --- | --- |
| `idea-ai-3d-web-ar` | Lightweight models for Three.js, model-viewer, and AR. |

### Tools

| Area | Tools | Spends coins |
| --- | --- | --- |
| Catalogue and pricing | `list_models`, `get_model`, `list_voices`, `quote_cost` | no |
| Results | `get_generation`, `wait_for_generation`, `check_generation` | no |
| Uploads | `upload_media` (picker, where the client shows it), `create_upload`, `get_upload`, `get_upload_batch` | no |
| Images | `create_image`, `edit_image` | yes |
| Video | `create_video` | yes |
| Audio | `create_audio` | yes |
| Text extraction | `extract_text_from_media` | yes |
| 3D | `create_3d_model`, `rig_3d_model`, `animate_3d_model`, `remesh_3d_model`, `retexture_3d_model`, `list_animation_moves`, `preview_3d` | yes, except `list_animation_moves` and `preview_3d` |

The hosted service decides which tools, models and options are available to your account.

## Example prompts

- "Make a square logo concept for a coffee shop called North Star."
- "Turn this image into a 5-second video."
- "Write a warm narration for this script and tell me what it costs first."
- "Create a 3D model of a low-poly fox, rig it and make it walk."
- "Add a hero image to the landing page."
- "Make an OG image for sharing on Twitter."
- "Generate a full SFX pack for my platformer game."
- "Create looping background music for each level of my game."
- "Voice these NPC dialogue lines with different characters."
- "Make a forest ambience loop to layer under the exploration music."
- "Create a tileable grass texture at 512×512."
- "Create a character model for my Three.js game with walk and idle animations."
- "Make an app icon and generate all the favicon sizes."
- "3D print a dragon miniature for my tabletop game."
- "Design a mounting bracket for my Raspberry Pi."
- "Make a 30-second game trailer with voice-over."

## Authentication and network

Authentication is OAuth 2.1 authorization code with PKCE and dynamic client registration; the client handles the flow. An unauthenticated request to `/mcp` gets `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.idea.ai/.well-known/oauth-protected-resource/mcp"`.

Network endpoints:

- `https://mcp.idea.ai/mcp`: hosted MCP (Streamable HTTP)
- `https://mcp.idea.ai/.well-known/oauth-protected-resource` and `/.well-known/oauth-protected-resource/mcp`: protected-resource metadata
- `https://oauth.idea.ai`: authorization server (`/oauth2/auth`, `/oauth2/token`, `/oauth2/register`, `/oauth2/revoke`, `/.well-known/oauth-authorization-server`)
- `https://oauth.creativefabrica.com`: the same authorization server on the legacy hostname, also listed in the metadata
- Upload URLs returned by `create_upload`, and media URLs returned by tools: used only to transfer media the user asked for

Credentials: an idea.ai account with a paid subscription. The plugin stores no API key and requests no filesystem, shell or hook access.

## Troubleshooting

- **Plugin missing:** reload your client and check that your organization allows marketplace plugins.
- **Needs authentication:** authenticate the idea.ai MCP server from your client and finish the browser sign-in.
- **Sign-in fails:** retry from the client's authentication prompt. When reporting the problem, don't share tokens, cookies or authorization codes.
- **`paid_subscription_required`:** the account has no paid Studio subscription. Subscribe at idea.ai, then retry.
- **No tools after sign-in:** check the MCP server status in your client and its MCP logs.
- **Generation rejected:** check your account, your coin balance and the error message. Don't automatically retry an operation that may cost coins.

## Privacy and terms

Prompts and tool arguments you send through MCP go to the hosted idea.ai service. Don't send secrets or sensitive information unless you are authorized to.

- [Privacy policy](https://www.idea.ai/p/privacy-policy)
- [Terms of service](https://www.idea.ai/p/terms-of-service)

## License

The plugin configuration, skills and documentation are released under the [MIT license](LICENSE), copyright 2026 Creative Fabrica B.V. The license does not cover the hosted service. The idea.ai name and the logo in `assets/logo.svg` are trademarks of Creative Fabrica B.V. and are not licensed under MIT.

## Support

For help with the idea.ai MCP plugin, contact [hi@idea.ai](mailto:hi@idea.ai).
