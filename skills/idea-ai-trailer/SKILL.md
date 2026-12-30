---
name: idea-ai-trailer
description: >-
  Create short promo or demo video clips with idea.ai for games and apps. Combines
  create_video (from screenshots or prompts), voice-over (eleven_v3), and background
  music, then assembles locally with ffmpeg. Use when the user asks for a game trailer,
  app promo video, demo clip, or promotional content.
when-to-use:
  - game trailer
  - app promo video
  - demo video
  - promotional clip
  - teaser video
  - launch trailer
  - gameplay trailer
---

# Promotional trailers with idea.ai

Create short promotional videos for games and apps using the `idea-ai` MCP server.
Combines video generation, voice-over narration, and background music, assembled
locally with ffmpeg.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request. **Quote the total cost for all components upfront.**

## Workflow

### 1. Plan the trailer

Structure a typical 30-60 second trailer:

| Section | Duration | Content |
| --- | --- | --- |
| Hook | 3-5s | Eye-catching opening shot |
| Features | 15-30s | Key gameplay/features with VO |
| Highlight | 10-15s | Best moments, action |
| CTA | 5-10s | Logo, "Available Now", etc. |

Gather assets:
- Screenshots or concept art for video generation
- Script for voice-over
- Mood/style for music

### 2. Generate video clips

**From screenshots (image-to-video):**
```
list_models   # filter to "video" modality
get_model     # check image-to-video options
quote_cost    # for each clip

# Upload screenshots if needed
create_upload -> PUT image -> get_upload

create_video -> wait_for_generation -> get_generation
```

**From prompts (text-to-video):**
```
quote_cost
create_video  # text prompt describing the scene
wait_for_generation -> get_generation
```

Download each clip:
```bash
curl -o clips/scene_01.mp4 "<result_url>"
curl -o clips/scene_02.mp4 "<result_url>"
```

### 3. Generate voice-over

```
list_voices   # pick a voice matching the brand
get_model     # model: eleven_v3
quote_cost

create_audio -> wait_for_generation -> get_generation
```

Script tips:
- Keep it concise (150 words ≈ 60 seconds)
- Match tone to the game/app (epic, friendly, professional)
- Include pauses: "..." in the script

```bash
curl -o audio/voiceover.mp3 "<result_url>"
```

### 4. Generate background music

```
list_models   # music models: eleven_music_v1 or seed_audio_1_0
get_model
quote_cost

create_audio -> wait_for_generation -> get_generation
```

Match music to trailer mood:
- Action game: Intense, driving beats
- Puzzle game: Upbeat, light
- Horror: Tense, atmospheric
- App: Professional, modern

```bash
curl -o audio/music.mp3 "<result_url>"
```

### 5. Assemble with ffmpeg

**Concatenate video clips:**
```bash
# Create input list
cat > clips.txt << EOF
file 'clips/scene_01.mp4'
file 'clips/scene_02.mp4'
file 'clips/scene_03.mp4'
EOF

# Concatenate (same resolution/codec)
ffmpeg -f concat -safe 0 -i clips.txt -c copy clips/combined.mp4

# If different resolutions, re-encode:
ffmpeg -f concat -safe 0 -i clips.txt -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2" -c:v libx264 -crf 23 clips/combined.mp4
```

**Add transitions between clips:**
```bash
# Crossfade transition (1 second)
ffmpeg -i scene_01.mp4 -i scene_02.mp4 -filter_complex \
  "[0:v][1:v]xfade=transition=fade:duration=1:offset=4[v]" \
  -map "[v]" transition.mp4
```

**Mix voice-over and music:**
```bash
# Lower music volume, keep VO clear
ffmpeg -i audio/voiceover.mp3 -i audio/music.mp3 -filter_complex \
  "[1:a]volume=0.3[music];[0:a][music]amix=inputs=2:duration=longest[a]" \
  -map "[a]" audio/mixed.mp3
```

**Combine video and audio:**
```bash
ffmpeg -i clips/combined.mp4 -i audio/mixed.mp3 \
  -c:v copy -c:a aac -shortest \
  trailer_final.mp4
```

### 6. Add text overlays (optional)

```bash
# Add title text
ffmpeg -i trailer_final.mp4 -vf \
  "drawtext=text='EPIC GAME':fontsize=72:fontcolor=white:x=(w-text_w)/2:y=(h-text_h)/2:enable='between(t,0,3)'" \
  -c:a copy trailer_with_text.mp4
```

For more complex text/graphics, consider:
- Using create_image to generate title cards
- Adding them as separate clips in the sequence

### Complete example script

```bash
#!/bin/bash
# Assemble trailer from generated assets

# 1. Normalize all clips to same format
for clip in clips/scene_*.mp4; do
  ffmpeg -i "$clip" -vf "scale=1920:1080,fps=30" -c:v libx264 -crf 23 "${clip%.mp4}_normalized.mp4"
done

# 2. Create concat list
ls clips/*_normalized.mp4 | sed "s/^/file '/" | sed "s/$/'/" > concat.txt

# 3. Concatenate
ffmpeg -f concat -safe 0 -i concat.txt -c copy video_only.mp4

# 4. Mix audio (VO + music at 30% volume)
ffmpeg -i audio/voiceover.mp3 -i audio/music.mp3 \
  -filter_complex "[1:a]volume=0.3[m];[0:a][m]amix=inputs=2:duration=first[a]" \
  -map "[a]" audio_mixed.mp3

# 5. Combine video + audio
ffmpeg -i video_only.mp4 -i audio_mixed.mp3 \
  -c:v copy -c:a aac -map 0:v -map 1:a -shortest \
  trailer_final.mp4

# 6. Clean up
rm clips/*_normalized.mp4 concat.txt video_only.mp4 audio_mixed.mp3

echo "Trailer created: trailer_final.mp4"
```

## Cost estimate template

Before starting, provide a full cost breakdown:

> "Here's the estimated cost for your trailer:
> - 4 video clips (5 seconds each): X coins each = 4X coins
> - Voice-over (45 seconds): Y coins
> - Background music (60 seconds): Z coins
>
> Total: approximately N coins
>
> I'll assemble everything locally with ffmpeg at no additional cost.
> Proceed?"

## Tips

- **Consistency**: Generate video clips in one session for consistent style
- **Pacing**: Shorter clips (3-5s) with cuts feel more dynamic
- **Audio sync**: Time VO script to match scene changes
- **Resolution**: Generate at target resolution (1080p for YouTube/social)
- **Aspect ratios**: 16:9 for YouTube, 9:16 for TikTok/Reels, 1:1 for Instagram

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
