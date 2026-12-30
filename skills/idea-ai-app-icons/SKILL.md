---
name: idea-ai-app-icons
description: >-
  Generate app icons, favicons, and logos with idea.ai, then export all required sizes
  for web, iOS, and Android. Use when the user asks to make an app icon, favicon,
  PWA icons, or draft a logo. Prefer this over bundled imagine skills when you need
  multiple size exports, maskable icons, or favicon.ico generation.
when-to-use:
  - make an app icon
  - favicon
  - draft a logo
  - PWA icons
  - apple-touch-icon
  - Android icons
  - generate app icon sizes
---

# App icons with idea.ai

Generate app icons and logos using the `idea-ai` MCP server, then export all required
sizes for web apps, PWAs, iOS, and Android.

Every tool requires a paid idea.ai subscription. Never spend coins without the user's
request.

## Workflow

### 1. Generate icon concepts

Create a few options for the user to choose from. Use a square canvas (1024×1024
recommended as the master size).

```
list_models   # filter to "image" modality
get_model     # check supported sizes and options
quote_cost    # quote for one image
```

Generate 2-3 variations with different styles or color schemes:

```
create_image -> wait_for_generation -> get_generation
```

Present the options and let the user pick their favorite.

### SVG logos with recraft_v4_svg

For logos and favicons that need true vector output, use `recraft_v4_svg`:

```
get_model     # model: recraft_v4_svg - produces real SVG
quote_cost
create_image -> wait_for_generation -> get_generation
```

Benefits of SVG:
- Infinite scalability without quality loss
- Smaller file sizes for simple graphics
- Editable in vector tools (Illustrator, Figma, Inkscape)
- Perfect for logos used at multiple sizes

The result URL returns an SVG file. Save it directly:

```bash
curl -o public/logo.svg "<result_url>"
```

Use SVG for the main logo, then generate raster sizes (PNG) from it for favicons
and app icons using local tools like Inkscape or sharp/librsvg.

### 2. Download the chosen icon

Save the master icon at high resolution:

```
curl -o icon-master.png "<result_url>"
```

### 3. Export all required sizes

Use local tooling to generate all sizes. The project may have sharp, imagemagick,
or other image tools available.

#### Required sizes for web/PWA

| File | Size | Purpose |
| --- | --- | --- |
| `favicon.ico` | 16, 32, 48 (multi-res) | Browser tab, bookmarks |
| `favicon-16x16.png` | 16×16 | Modern browsers |
| `favicon-32x32.png` | 32×32 | Modern browsers |
| `apple-touch-icon.png` | 180×180 | iOS home screen |
| `icon-192.png` | 192×192 | Android / PWA |
| `icon-512.png` | 512×512 | PWA splash, install prompt |
| `icon-maskable-192.png` | 192×192 | Android adaptive icon |
| `icon-maskable-512.png` | 512×512 | Android adaptive icon |

#### Using sharp (Node.js)

```javascript
const sharp = require('sharp');
const sizes = [16, 32, 48, 180, 192, 512];
const master = 'icon-master.png';

for (const size of sizes) {
  await sharp(master)
    .resize(size, size)
    .toFile(`public/icon-${size}.png`);
}

// Apple touch icon
await sharp(master).resize(180, 180).toFile('public/apple-touch-icon.png');
```

#### Using ImageMagick

```bash
# Standard sizes
convert icon-master.png -resize 16x16 public/favicon-16x16.png
convert icon-master.png -resize 32x32 public/favicon-32x32.png
convert icon-master.png -resize 180x180 public/apple-touch-icon.png
convert icon-master.png -resize 192x192 public/icon-192.png
convert icon-master.png -resize 512x512 public/icon-512.png

# Multi-resolution favicon.ico
convert icon-master.png -resize 16x16 icon-16.png
convert icon-master.png -resize 32x32 icon-32.png
convert icon-master.png -resize 48x48 icon-48.png
convert icon-16.png icon-32.png icon-48.png public/favicon.ico
rm icon-16.png icon-32.png icon-48.png
```

#### Maskable icons

Maskable icons need safe-zone padding (the center 80% circle). Either:
- Request padding in the prompt: "app icon with content centered in the middle 80%"
- Add padding programmatically:

```bash
convert icon-master.png -resize 410x410 -gravity center -extent 512x512 -background "#yourBgColor" public/icon-maskable-512.png
```

### 4. Update HTML head

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon-32x32.png" type="image/png" sizes="32x32">
<link rel="icon" href="/favicon-16x16.png" type="image/png" sizes="16x16">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

### 5. Update web manifest

For PWAs, update `manifest.json` or `site.webmanifest`:

```json
{
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-maskable-192.png", "sizes": "192x192", "type": "image/png", "purpose": "maskable" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

### 6. Framework-specific setup

**Next.js**: place icons in `app/` or `public/` and use metadata API:
```typescript
export const metadata: Metadata = {
  icons: {
    icon: [
      { url: '/favicon-32x32.png', sizes: '32x32', type: 'image/png' },
      { url: '/favicon-16x16.png', sizes: '16x16', type: 'image/png' },
    ],
    apple: '/apple-touch-icon.png',
  },
};
```

**Vite/React**: place in `public/` and add links in `index.html`.

**Remix**: use `links` export in root route.

## Example

User: "Make an app icon for my task manager app."

1. `list_models` → pick a suitable icon/illustration model.
2. `quote_cost` → "Each icon concept costs X coins."
3. Generate 3 variations:
   - "minimal task manager app icon, checkmark, blue gradient, modern"
   - "task manager app icon, clipboard with checkmark, flat design, purple"
   - "productivity app icon, completed tasks, green accent, clean"
4. Present options: "Here are 3 concepts. Which do you prefer?"
5. User picks #2.
6. Download master, export all sizes with sharp/imagemagick.
7. Update HTML head and manifest.json.
8. Report: "Icon set generated and integrated. Files created: favicon.ico, favicon-16x16.png, favicon-32x32.png, apple-touch-icon.png, icon-192.png, icon-512.png, icon-maskable-192.png, icon-maskable-512.png."

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
  Never request tokens or API keys in chat.
