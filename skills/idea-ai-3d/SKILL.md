---
name: idea-ai-3d
description: >-
  Create 3D models with idea.ai and rig, animate, remesh or retexture them through
  the idea-ai MCP server. Use when the user asks for a 3D model, a GLB or FBX
  asset, a rigged or animated character, a lower-poly mesh, or new textures on a
  3D model, or mentions idea.ai 3D.
---

# 3D models with idea.ai

The `idea-ai` MCP server creates and edits 3D models. Paid calls spend coins from
the user's idea.ai balance. Never spend coins on something the user did not ask for.

## Create

1. `create_3d_model`: from a text prompt (text-to-3D), or from an image passed in
   `files` (image-to-3D). Use `list_models` and `get_model` to pick a model and
   valid options.
2. Quote with `quote_cost` using the same inputs, and tell the user the cost.
3. Generate, then `wait_for_generation` until done and `get_generation` for the
   result. `preview_3d` opens the interactive preview where the client supports it.

## Work on a finished model

Each action runs on a finished model given by its `generationId` or, except for
animation, a GLB `url`.

| The user wants | Tool | Notes |
| --- | --- | --- |
| A skeleton so a character can move | `rig_3d_model` | Returns the rigged GLB plus FBX and walk/run clips |
| A rigged character to perform moves | `animate_3d_model` | Pick moves with `list_animation_moves` and pass their `actionId`; clips play in the order given |
| Fewer or different faces | `remesh_3d_model` | `options.target_polycount` sets the face count |
| A new look, same shape | `retexture_3d_model` | Give exactly one of a `prompt` or a `styleImageUrl` |

Quote each action with `quote_cost` using that tool's model and the same options
before running it, and wait for the result the same way as for creation.

Typical character flow: `create_3d_model` → `rig_3d_model` → `animate_3d_model`.
Confirm with the user before each paid step if they did not ask for the whole flow.

## Errors

Report errors as returned, including `paid_subscription_required`. Do not
automatically retry a call that may already have charged coins. If sign-in is
required, ask the user to connect their idea.ai account through the client's
sign-in flow; never ask for a token or API key in chat.
