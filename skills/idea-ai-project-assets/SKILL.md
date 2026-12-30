---
name: idea-ai-project-assets
description: >-
  Generate production-ready images for web projects with idea.ai and save them into
  the project's asset folder. Use when the user asks to add a hero image, placeholder
  images, background, illustration, or Open Graph / social preview image to their
  site or app. Prefer this over bundled imagine skills when you need multiple model
  choices, specific dimensions, or when saving assets directly into the project.
when-to-use:
  - add a hero image
  - placeholder images for this page
  - make an OG image
  - social preview image
  - background image for the header
  - illustration for the landing page
  - generate images for my website
---

# Project assets with idea.ai

Generate images for web projects using the `idea-ai` MCP server and integrate them
directly into the codebase. This skill covers hero images, placeholders, backgrounds,
illustrations, and Open Graph / Twitter Card images.

Every tool requires a paid idea.ai subscription. Never spend coins without the user's
request.

## Workflow

### 1. Inspect the project

Before generating, understand where assets belong and what dimensions are needed:

- **Asset folder**: look for `public/`, `assets/`, `static/`, `src/assets/`, `images/`,
  or the framework's convention (Next.js uses `public/`, Vite uses `public/` or
  `src/assets/`).
- **Dimensions**: check existing images, CSS/Tailwind classes, or component props for
  expected sizes. Common defaults:
  - Hero: 1920×1080 or 1440×600
  - OG/Twitter: 1200×630
  - Placeholder cards: 400×300 or 16:9 aspect
- **Format**: prefer WebP for general use; use PNG for transparency; JPEG for photos
  where WebP isn't supported.

### 2. Pick a model and quote the cost

```
list_models  # filter to "image" modality
get_model    # check options, supported sizes, file inputs
quote_cost   # same prompt, options, dimensions you'll use
```

Tell the user the coin cost before generating.

### 3. Generate the image

Use `create_image` for new images or `edit_image` to modify an existing one (e.g.,
resize, add text overlay, change background). Do not use `generate` or
`generate_with_upload`—they are deprecated.

```
create_image -> wait_for_generation -> get_generation
```

### 4. Download and save

Fetch the result URL and write it to the asset folder with a descriptive filename:

```
curl -o public/images/hero-coffee-shop.webp "<result_url>"
```

Use the format the project expects. Convert if needed with local tools (`sharp`,
`imagemagick`, `ffmpeg`).

### 5. Wire into code

- **Image tags**: add `<img>` or the framework's Image component with proper `alt`,
  `width`, `height`, and lazy loading.
- **OG / Twitter meta tags**: update `<head>` or the framework's metadata config:

```html
<meta property="og:image" content="/images/og-preview.png" />
<meta name="twitter:image" content="/images/og-preview.png" />
<meta name="twitter:card" content="summary_large_image" />
```

- **Alt text**: always add meaningful alt text describing the image content for
  accessibility.

## Example

User: "Add a hero image of a mountain sunrise for the landing page."

1. Inspect: Next.js project, assets go in `public/images/`, hero slot is 1440×600.
2. `list_models` → pick a photorealistic model.
3. `quote_cost` with prompt "panoramic mountain sunrise, golden hour light, dramatic
   clouds" at 1440×600 → tell user "This will cost X coins."
4. `create_image` → `wait_for_generation` → `get_generation`.
5. Download to `public/images/hero-mountain-sunrise.webp`.
6. Update the Hero component:
   ```jsx
   <Image src="/images/hero-mountain-sunrise.webp" alt="Mountain sunrise with golden light and dramatic clouds" width={1440} height={600} priority />
   ```

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error as returned. Never
  automatically retry a call that may have spent coins.
- Authentication required: ask the user to connect their idea.ai account through
  the client's sign-in flow. Never request tokens or API keys in chat.
