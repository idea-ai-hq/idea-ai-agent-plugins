---
name: idea-ai-ambience
description: >-
  Generate ambient environment loops with idea.ai for layering under music: forest
  sounds, rain, city ambience, dungeon drips, wind, and more. Uses eleven_sound_effects_v1
  or seed_audio_1_0. Includes local loop trimming for seamless playback. Use when
  the user asks for ambient audio, environment sounds, or background atmosphere.
when-to-use:
  - ambient sounds
  - environment audio
  - forest ambience
  - rain sounds
  - city background noise
  - dungeon atmosphere
  - wind loop
  - background ambience
---

# Ambient audio with idea.ai

Generate environment ambience loops using the `idea-ai` MCP server with
`eleven_sound_effects_v1` or `seed_audio_1_0` models. Creates atmospheric audio
designed to layer under music and enhance immersion.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Plan the ambience set

Identify environments in the game/app:

| Environment | Key sounds | Layer with |
| --- | --- | --- |
| Forest | Birds, rustling leaves, distant stream | Exploration music |
| Rain | Rainfall, thunder, drips | Menu, calm scenes |
| City | Traffic, distant voices, footsteps | Urban levels |
| Dungeon | Drips, echoes, distant rumbles | Tension music |
| Cave | Wind, water drops, echoes | Exploration |
| Beach | Waves, seagulls, wind | Calm scenes |
| Space station | Hums, beeps, air circulation | Sci-fi levels |

### 2. Verify models

```
list_models   # filter to "audio" modality
get_model     # check eleven_sound_effects_v1 or seed_audio_1_0
```

Confirm duration options and style parameters.

### 3. Quote and generate

```
quote_cost   # tell user cost per ambient track
create_audio -> wait_for_generation -> get_generation
```

Prompt tips for good ambience:
- Request longer duration (60-120 seconds)
- Specify "ambient", "atmospheric", "loopable"
- Describe the environment clearly
- Avoid sudden events that break looping

Example prompt: "ambient forest atmosphere, gentle bird songs, light breeze through
leaves, distant stream, peaceful, 90 seconds, suitable for looping"

### 4. Download and organize

```
audio/ambience/
├── forest.mp3
├── rain.mp3
├── city.mp3
├── dungeon.mp3
└── cave.mp3
```

### 5. Create seamless loops

**Seamless loops are not guaranteed.** Process locally with ffmpeg:

```bash
# Check the track for good loop points (listen first)
# Trim to a clean loop point
ffmpeg -i forest.mp3 -ss 0 -t 85.2 forest_trimmed.mp3

# Crossfade the end into the beginning for seamless loop
ffmpeg -i forest_trimmed.mp3 -filter_complex \
  "afade=t=out:st=83:d=2,apad=pad_dur=2,afade=t=in:d=2" \
  forest_loop.mp3

# Alternative: use a crossfade filter
ffmpeg -i forest.mp3 -filter_complex \
  "[0]atrim=end=85[main];[0]atrim=start=83[tail];[tail][main]acrossfade=d=2" \
  audio/ambience/forest_loop.mp3
```

Report to the user if a track doesn't loop smoothly and offer to regenerate or
adjust the trim points.

### 6. Format conversion

```bash
# OGG for web (smaller file size)
ffmpeg -i forest_loop.mp3 -c:a libvorbis -q:a 5 audio/ambience/forest.ogg
```

### 7. Integration for layering

Ambience should play independently and layer with music:

**Web/Howler.js:**
```javascript
const ambience = new Howl({
  src: ['/audio/ambience/forest.ogg'],
  loop: true,
  volume: 0.3,  // Lower than music
});

const music = new Howl({
  src: ['/audio/music/exploration.ogg'],
  loop: true,
  volume: 0.6,
});

// Play both simultaneously
ambience.play();
music.play();

// Crossfade between environments
function changeAmbience(newAmbience, duration = 2000) {
  ambience.fade(0.3, 0, duration);
  setTimeout(() => {
    ambience.stop();
    ambience = new Howl({ src: [newAmbience], loop: true, volume: 0 });
    ambience.play();
    ambience.fade(0, 0.3, duration);
  }, duration);
}
```

**Three.js with positional audio:**
```javascript
// Ambient audio (non-positional, everywhere)
const listener = new THREE.AudioListener();
camera.add(listener);

const ambience = new THREE.Audio(listener);
audioLoader.load('/audio/ambience/forest.ogg', (buffer) => {
  ambience.setBuffer(buffer);
  ambience.setLoop(true);
  ambience.setVolume(0.3);
  ambience.play();
});
```

## Layering tips

- **Volume balance**: Ambience at 20-40% volume, music at 50-70%
- **Frequency separation**: Ambience fills the background, shouldn't compete with
  music melodies
- **Transitions**: Crossfade ambience when changing environments (1-3 seconds)
- **Dynamic mixing**: Lower ambience during dialogue, raise during exploration

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
