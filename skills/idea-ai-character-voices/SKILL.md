---
name: idea-ai-character-voices
description: >-
  Generate NPC dialogue and character voice lines with idea.ai from a script or
  dialogue file. Assign distinct voices to each character via list_voices, generate
  with eleven_v3, and output one file per line with a manifest. Use when the user
  asks for character voices, NPC dialogue, voice acting, or spoken lines for their
  game or app.
when-to-use:
  - character voices
  - NPC dialogue
  - voice lines for my game
  - spoken dialogue
  - voice acting
  - generate character speech
  - dialogue audio files
---

# Character voices with idea.ai

Generate voice lines for game characters and NPCs using the `idea-ai` MCP server
with the `eleven_v3` model. Processes dialogue scripts, assigns voices per character,
and outputs organized audio files with a manifest.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Parse the dialogue script

Accept dialogue in various formats:

**Simple format:**
```
GUARD: Halt! Who goes there?
PLAYER: I'm just a traveler.
GUARD: Show me your papers.
MERCHANT: Welcome to my shop! Take a look around.
```

**JSON format:**
```json
{
  "lines": [
    { "character": "guard", "id": "guard_01", "text": "Halt! Who goes there?" },
    { "character": "guard", "id": "guard_02", "text": "Show me your papers." },
    { "character": "merchant", "id": "merchant_01", "text": "Welcome to my shop!" }
  ]
}
```

### 2. Assign voices to characters

```
list_voices   # get available voice IDs and descriptions
```

Pick a distinct voice for each character based on their personality:

| Character | Voice style | Voice ID |
| --- | --- | --- |
| Guard | Deep, authoritative | (from list_voices) |
| Merchant | Friendly, warm | (from list_voices) |
| Elder | Wise, slow | (from list_voices) |
| Child | High, energetic | (from list_voices) |

Present the voice assignments to the user for approval before generating.

### 3. Verify model options

```
get_model   # model: eleven_v3
```

Confirm available options (voice, stability, style parameters).

### 4. Quote the full script

Calculate total cost and get user confirmation:

```
quote_cost   # for one representative line
```

"This script has 24 lines across 4 characters. Estimated cost: X coins. Proceed?"

### 5. Generate each line

For each dialogue line:

```
create_audio -> wait_for_generation -> get_generation
```

Pass the character's assigned voice ID in the model options.

### 6. Save with structured naming

```
audio/dialogue/
├── guard/
│   ├── guard_01_halt_who_goes_there.mp3
│   └── guard_02_show_me_your_papers.mp3
├── merchant/
│   └── merchant_01_welcome_to_my_shop.mp3
└── manifest.json
```

Naming convention: `{character}_{id}_{text_slug}.mp3`

### 7. Generate the manifest

**JSON manifest (dialogue-manifest.json):**
```json
{
  "characters": {
    "guard": {
      "voiceId": "voice_abc123",
      "lines": {
        "guard_01": {
          "text": "Halt! Who goes there?",
          "file": "audio/dialogue/guard/guard_01_halt_who_goes_there.mp3"
        },
        "guard_02": {
          "text": "Show me your papers.",
          "file": "audio/dialogue/guard/guard_02_show_me_your_papers.mp3"
        }
      }
    },
    "merchant": {
      "voiceId": "voice_def456",
      "lines": {
        "merchant_01": {
          "text": "Welcome to my shop!",
          "file": "audio/dialogue/merchant/merchant_01_welcome_to_my_shop.mp3"
        }
      }
    }
  }
}
```

**TypeScript manifest (dialogue.ts):**
```typescript
export const DIALOGUE = {
  guard: {
    guard_01: '/audio/dialogue/guard/guard_01_halt_who_goes_there.mp3',
    guard_02: '/audio/dialogue/guard/guard_02_show_me_your_papers.mp3',
  },
  merchant: {
    merchant_01: '/audio/dialogue/merchant/merchant_01_welcome_to_my_shop.mp3',
  },
} as const;

export type Character = keyof typeof DIALOGUE;
export type DialogueId<C extends Character> = keyof typeof DIALOGUE[C];
```

### 8. Integration example

```typescript
import { DIALOGUE } from './dialogue';

class DialoguePlayer {
  private audio: HTMLAudioElement | null = null;

  play(character: string, lineId: string): Promise<void> {
    return new Promise((resolve) => {
      const path = DIALOGUE[character]?.[lineId];
      if (!path) return resolve();
      
      this.audio = new Audio(path);
      this.audio.onended = () => resolve();
      this.audio.play();
    });
  }

  stop() {
    this.audio?.pause();
  }
}

// Usage
const dialogue = new DialoguePlayer();
await dialogue.play('guard', 'guard_01');
await dialogue.play('guard', 'guard_02');
```

## Tips

- **Consistency**: Generate all lines for one character in sequence to maintain
  voice consistency within a session.
- **Emotion**: Include emotional direction in the text or prompt: "(angrily) Halt!"
- **Pacing**: Short lines work better; break long speeches into multiple files.
- **Review**: Listen to generated lines and offer to regenerate any that don't
  sound right (with user approval for the coin cost).

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
