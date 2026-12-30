---
name: idea-ai-game-sfx
description: >-
  Generate complete sound effect packs for games with idea.ai: UI sounds (clicks,
  hovers, confirms), player actions (jump, land, hit, death), pickups, and environment
  sounds. Outputs consistently named short audio files plus a manifest for easy
  integration. Use when the user asks for game sound effects, UI audio, or a full
  SFX pack.
when-to-use:
  - game sound effects
  - UI click sounds
  - jump sound effect
  - pickup sound
  - hit sound
  - death sound
  - SFX pack for my game
  - button click audio
---

# Game sound effects with idea.ai

Generate complete SFX packs using the `idea-ai` MCP server with the
`eleven_sound_effects_v1` model. Creates short, game-ready audio files with
consistent naming and a manifest for easy integration.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Plan the SFX pack

Identify the sounds needed. Common categories:

| Category | Examples |
| --- | --- |
| UI | click, hover, confirm, cancel, back, error, notification |
| Player | jump, land, footstep, hit, death, heal, levelup |
| Pickups | coin, gem, powerup, health, ammo, key |
| Combat | swing, impact, explosion, projectile, block |
| Environment | door_open, door_close, chest_open, switch |

### 2. Verify the model

```
get_model  # model: eleven_sound_effects_v1
```

Confirm available options (duration, style parameters) before generating.

### 3. Quote and generate

For each sound effect:

```
quote_cost   # tell user the cost per sound
create_audio -> wait_for_generation -> get_generation
```

Quote the total pack cost upfront: "This pack of 15 sound effects will cost
approximately X coins. Proceed?"

### 4. Download with consistent naming

Save files to the game's audio folder with a clear naming convention:

```
audio/sfx/
├── ui_click.mp3
├── ui_hover.mp3
├── ui_confirm.mp3
├── player_jump.mp3
├── player_land.mp3
├── player_hit.mp3
├── pickup_coin.mp3
└── ...
```

Convert format if needed (MP3, OGG, WAV) using ffmpeg:

```bash
ffmpeg -i input.mp3 -c:a libvorbis -q:a 4 audio/sfx/ui_click.ogg
```

### 5. Generate a manifest

Create a manifest file mapping logical names to file paths:

**JSON (sfx-manifest.json):**
```json
{
  "ui": {
    "click": "audio/sfx/ui_click.ogg",
    "hover": "audio/sfx/ui_hover.ogg",
    "confirm": "audio/sfx/ui_confirm.ogg"
  },
  "player": {
    "jump": "audio/sfx/player_jump.ogg",
    "land": "audio/sfx/player_land.ogg",
    "hit": "audio/sfx/player_hit.ogg"
  },
  "pickup": {
    "coin": "audio/sfx/pickup_coin.ogg"
  }
}
```

**TypeScript (sfx.ts):**
```typescript
export const SFX = {
  ui: {
    click: '/audio/sfx/ui_click.ogg',
    hover: '/audio/sfx/ui_hover.ogg',
    confirm: '/audio/sfx/ui_confirm.ogg',
  },
  player: {
    jump: '/audio/sfx/player_jump.ogg',
    land: '/audio/sfx/player_land.ogg',
    hit: '/audio/sfx/player_hit.ogg',
  },
  pickup: {
    coin: '/audio/sfx/pickup_coin.ogg',
  },
} as const;
```

### 6. Integration example

```typescript
import { SFX } from './sfx';

const audioCache = new Map<string, HTMLAudioElement>();

function playSFX(path: string) {
  let audio = audioCache.get(path);
  if (!audio) {
    audio = new Audio(path);
    audioCache.set(path, audio);
  }
  audio.currentTime = 0;
  audio.play();
}

// Usage
playSFX(SFX.ui.click);
playSFX(SFX.player.jump);
```

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
