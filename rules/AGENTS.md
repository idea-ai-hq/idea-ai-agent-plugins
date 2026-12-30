# idea.ai

This plugin connects you to idea.ai's hosted MCP server (`idea-ai`, `https://mcp.idea.ai/mcp`), which generates and edits images, video, speech, music, sound effects and 3D models with many AI models.

- Every tool requires a paid idea.ai Studio subscription and generations spend idea.ai coins.
- Before a paid generation, call `quote_cost` with the same model, prompt, options and inputs and tell the user the coin cost.
- Use `list_models` and `get_model` to pick a model and its allowed options, and do not use the deprecated `generate` or `generate_with_upload` tools.
- For task-specific workflows (3D, 3D printing, game assets, audio, app icons, web assets, trailers) activate the matching `idea-ai-*` skill.
- If a call returns `paid_subscription_required`, tell the user they need a paid idea.ai Studio plan (https://www.idea.ai), and if authentication is required use the Antigravity MCP sign-in (`/mcp`, then Authenticate on idea-ai); never ask for a token or API key.
- Do not automatically retry a generation that may already have charged coins.
