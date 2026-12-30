---
name: idea-ai-generate
description: >-
  Generate or edit images, video, speech, music and sound effects, or extract text
  from media, with idea.ai through the idea-ai MCP server. Use when the user asks
  to create, generate, edit or animate an image, make a video, produce a voice-over,
  narration, music or sound effect, or transcribe media, or mentions idea.ai.
---

# Generate media with idea.ai

The `idea-ai` MCP server is idea.ai's hosted generation service. Paid calls spend
coins from the user's idea.ai balance, and every tool needs a paid idea.ai
subscription. Never spend coins on something the user did not ask for.

## Workflow

1. **Pick the tool for the job.**

   | The user wants | Tool |
   | --- | --- |
   | An image from a prompt, or an image from a video / reference images | `create_image` |
   | To change an existing image | `edit_image` |
   | A video from a prompt, from frames, reference images, audio or a source video | `create_video` |
   | Speech, dialogue, music or sound effects | `create_audio` |
   | A transcript or the text inside an image or document | `extract_text_from_media` |
   | A 3D model | see the `idea-ai-3d` skill |

   Do not use `generate` or `generate_with_upload`; they are deprecated.

2. **Choose a model.** Call `list_models` filtered to the tool's modality, then
   `get_model` for the chosen model's options and input-file rules (roles, counts,
   formats, limits). Use only options the model's schema allows. For speech, get a
   voice id from `list_voices` and pass it as the model's voice option.
3. **Bring in input media.**
   - A result idea.ai already produced, or any public URL: pass it as `files[].url`.
     Do not ask the user to upload something that already has a URL.
   - A local file the agent can read: `create_upload` with `fileName` and
     `fileSizeBytes`, PUT the raw bytes to the returned `uploadUrl` with the
     returned `mimeType` as `Content-Type` and no `Authorization` header, then
     `get_upload` until it is `ready`, and pass `files[].uploadId`.
   - `upload_media` shows a picker in clients that render it; if it is not
     available, use one of the two routes above.
   Each file takes exactly one of `url` or `uploadId`, plus its `role`.
4. **Quote before spending.** Call `quote_cost` with the same model, prompt,
   options and inputs you will generate with, and tell the user the coin cost.
   If the user asked you to just do it, still show the quote in your reply.
5. **Generate, then wait.** Call the operation tool. Then call
   `wait_for_generation` (up to about 45 seconds per call) until the generation
   finishes, with a cap of about ten minutes, and use `get_generation` to show the
   result and its URLs. Never invent ids, statuses or URLs.
6. **Chain edits** by passing the finished result's URL to the next tool.

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Not enough coins or a rejected generation: report the error as returned. Do not
  automatically retry a call that may already have charged coins.
- If authentication is required, ask the user to connect their idea.ai account
  through the client's sign-in flow. Never ask them to paste a token or API key.
