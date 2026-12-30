---
name: idea-ai-game-assets
description: >-
  Router for game asset generation with idea.ai. Directs to specialized skills:
  game-sfx for sound effects, game-music for background tracks, character-voices
  for dialogue, ambience for environment loops, 3d-game-ready for optimized models,
  and textures for tileable materials. Use when the user asks generally for game
  assets without specifying a type.
when-to-use:
  - game assets
  - assets for my game
---

# Game assets with idea.ai

This skill routes to specialized game asset skills. Choose the right skill based
on what you need:

## Audio

| Need | Skill | Examples |
| --- | --- | --- |
| Sound effects | `idea-ai-game-sfx` | UI clicks, jump, hit, death, pickups |
| Background music | `idea-ai-game-music` | Menu theme, level music, boss battle |
| Character dialogue | `idea-ai-character-voices` | NPC lines, voice acting |
| Environment audio | `idea-ai-ambience` | Forest, rain, city, dungeon atmosphere |

## Visual

| Need | Skill | Examples |
| --- | --- | --- |
| Tileable textures | `idea-ai-textures` | Grass, stone, wood, metal surfaces |
| App icons | `idea-ai-app-icons` | Game icon, favicon, store listing |

## 3D

| Need | Skill | Examples |
| --- | --- | --- |
| Game-ready models | `idea-ai-3d-game-ready` | Characters, props with poly budgets |
| Web/AR models | `idea-ai-3d-web-ar` | Lightweight models for browsers |
| General 3D | `idea-ai-3d` | Any 3D model creation and manipulation |

## Promo

| Need | Skill | Examples |
| --- | --- | --- |
| Trailers | `idea-ai-trailer` | Game trailer, promo video, demo clip |

## Quick start

Tell me what you need and I'll use the appropriate specialized skill:

- "I need jump and hit sound effects" → `idea-ai-game-sfx`
- "Create background music for my menu" → `idea-ai-game-music`
- "Generate voice lines for my NPCs" → `idea-ai-character-voices`
- "Make a forest ambience loop" → `idea-ai-ambience`
- "Create a tileable grass texture" → `idea-ai-textures`
- "I need a low-poly character for my game" → `idea-ai-3d-game-ready`
- "Make a game trailer" → `idea-ai-trailer`

All skills use the `idea-ai` MCP server and require a paid idea.ai subscription.
Each will quote costs before spending coins.
