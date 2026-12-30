---
name: idea-ai-game-music
description: >-
  Generate looping background music tracks for games with idea.ai: menu themes,
  level music, boss battles, victory fanfares, and ambient scores. Uses eleven_music_v1
  or seed_audio_1_0 models. Includes local loop trimming with ffmpeg when needed.
  Use when the user asks for game music, background tracks, or scene-specific audio.
when-to-use:
  - game background music
  - menu theme music
  - level music
  - boss battle music
  - victory music
  - ambient game music
  - looping background track
---

# Game music with idea.ai

Generate background music tracks for games using the `idea-ai` MCP server with
`eleven_music_v1` or `seed_audio_1_0` models. Creates scene-appropriate tracks
with consistent mood and tempo.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Plan the soundtrack

Identify tracks needed for each game scene:

| Scene | Mood | Tempo | Duration |
| --- | --- | --- | --- |
| Main menu | Inviting, calm | Medium | 60-90s |
| Exploration | Curious, light | Medium | 90-120s |
| Combat/Action | Intense, driving | Fast | 60-90s |
| Boss battle | Epic, dramatic | Fast | 90-120s |
| Victory | Triumphant, uplifting | Medium | 15-30s |
| Game over | Somber, reflective | Slow | 15-30s |
| Ambient | Atmospheric, subtle | Slow | 120s+ |

### 2. Verify models and choose

```
list_models   # filter to "audio" / music modality
get_model     # check eleven_music_v1 or seed_audio_1_0 options
```

- `eleven_music_v1`: general music generation
- `seed_audio_1_0`: alternative music model

Confirm available options (duration, genre, mood parameters).

### 3. Quote and generate

```
quote_cost   # same prompt and options you'll use
create_audio -> wait_for_generation -> get_generation
```

Quote the full soundtrack cost: "This 6-track soundtrack will cost approximately
X coins. Proceed?"

### 4. Download and organize

```
audio/music/
├── menu_theme.mp3
├── exploration.mp3
├── combat.mp3
├── boss_battle.mp3
├── victory.mp3
└── game_over.mp3
```

### 5. Create seamless loops (when needed)

**Seamless loops are not guaranteed by the models.** Check each track and trim/
crossfade locally with ffmpeg if needed:

```bash
# Trim to loop point (find a good cut point by listening)
ffmpeg -i boss_battle.mp3 -ss 0 -t 87.5 -c copy boss_battle_trimmed.mp3

# Crossfade for seamless loop (2-second fade)
ffmpeg -i track.mp3 -filter_complex \
  "[0]atrim=end=88[main];[0]atrim=start=86[tail];[tail][main]acrossfade=d=2:c1=tri:c2=tri" \
  track_loop.mp3
```

Always listen to verify the loop sounds natural. Report to the user if a track
doesn't loop well and offer to regenerate or manually adjust.

### 6. Format conversion

Convert to game-friendly formats:

```bash
# OGG for web/Godot
ffmpeg -i menu_theme.mp3 -c:a libvorbis -q:a 6 audio/music/menu_theme.ogg

# WAV for Unity (if needed)
ffmpeg -i menu_theme.mp3 audio/music/menu_theme.wav
```

### 7. Integration

**Web/Three.js:**
```javascript
const listener = new THREE.AudioListener();
camera.add(listener);

const music = new THREE.Audio(listener);
const loader = new THREE.AudioLoader();
loader.load('/audio/music/exploration.ogg', (buffer) => {
  music.setBuffer(buffer);
  music.setLoop(true);
  music.setVolume(0.5);
  music.play();
});
```

**Godot:**
```gdscript
var music = preload("res://audio/music/exploration.ogg")
$MusicPlayer.stream = music
$MusicPlayer.play()
```

## Maintaining consistency

For a cohesive soundtrack:
- Use similar instrumentation across tracks
- Keep tempo relationships logical (menu slower than combat)
- Match the game's art style (8-bit visuals → chiptune, realistic → orchestral)
- Generate tracks in the same session when possible for style consistency

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
