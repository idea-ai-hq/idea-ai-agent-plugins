---
name: idea-ai-textures
description: >-
  Generate tileable game textures with idea.ai: grass, stone, wood, metal, fabric,
  and more. Uses image models at power-of-two sizes for GPU efficiency. Note: there
  is no dedicated PBR model, so normal/roughness maps are derived locally or skipped.
  Use when the user asks for game textures, tileable materials, or surface patterns.
when-to-use:
  - game texture
  - tileable texture
  - grass texture
  - stone texture
  - wood texture
  - material texture
  - seamless texture
  - floor texture
  - wall texture
---

# Game textures with idea.ai

Generate tileable textures for games using the `idea-ai` MCP server image models.
Creates seamless, game-ready textures at power-of-two sizes.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Determine texture requirements

- **Size**: Power-of-two for GPU efficiency: 256×256, 512×512, 1024×1024, 2048×2048
- **Style**: Match the game's art direction (realistic, stylized, pixel art)
- **Tiling**: Must be seamless/tileable for repeating surfaces

### 2. Choose a model

```
list_models   # filter to "image" modality
get_model     # check options and supported sizes
```

Pick a model that matches the desired style (photorealistic, illustrated, etc.).

### 3. Quote and generate

```
quote_cost   # with your prompt and size
create_image -> wait_for_generation -> get_generation
```

### Prompt tips for tileable textures

Include these keywords for better tiling:
- "seamless", "tileable", "repeating pattern"
- "top-down view" or "flat" for floor/ground textures
- "front view" for wall textures
- Avoid: directional lighting, strong shadows, unique features

**Good prompts:**
- "seamless tileable grass texture, top-down view, game-ready, 512x512"
- "seamless stone wall texture, medieval, front view, tileable, 1024x1024"
- "seamless wooden planks texture, horizontal boards, tileable, 512x512"

### 4. Download and save

```bash
curl -o textures/grass_diffuse.png "<result_url>"
```

Standard naming convention:
```
textures/
├── grass_diffuse.png      # Color/albedo
├── stone_diffuse.png
├── wood_diffuse.png
└── metal_diffuse.png
```

### 5. PBR maps (optional, local derivation)

**There is no dedicated PBR-map model in idea.ai.** For normal maps, roughness maps,
and other PBR textures, you have three options:

#### Option A: Skip PBR maps
For stylized games or simple materials, the diffuse texture alone is often sufficient.

#### Option B: Derive locally with tools
Use local tools to generate approximate PBR maps:

**Using ImageMagick for a basic normal map:**
```bash
# Convert to grayscale height map
convert grass_diffuse.png -colorspace Gray grass_height.png

# Generate normal map (requires separate tool like NormalMapOnline or similar)
```

**Using a dedicated tool (if available):**
```bash
# materialize, laigter, or similar
materialize --input grass_diffuse.png --output-normal grass_normal.png
```

#### Option C: Note the limitation
Tell the user: "PBR maps (normal, roughness, metallic) would need to be created
separately using specialized tools like Materialize, Laigter, or manually in
image editing software. The idea.ai image models generate color textures only."

### 6. Integration

**Three.js:**
```javascript
const textureLoader = new THREE.TextureLoader();
const grassTexture = textureLoader.load('/textures/grass_diffuse.png');
grassTexture.wrapS = grassTexture.wrapT = THREE.RepeatWrapping;
grassTexture.repeat.set(10, 10);  // Tile 10x10

const material = new THREE.MeshStandardMaterial({
  map: grassTexture,
  // normalMap: normalTexture,  // If you have one
  // roughnessMap: roughnessTexture,
});
```

**Godot:**
```gdscript
var texture = preload("res://textures/grass_diffuse.png")
var material = StandardMaterial3D.new()
material.albedo_texture = texture
material.uv1_scale = Vector3(10, 10, 1)  # Tiling
```

**Unity:**
```csharp
Material mat = new Material(Shader.Find("Standard"));
mat.mainTexture = Resources.Load<Texture2D>("textures/grass_diffuse");
mat.mainTextureScale = new Vector2(10, 10);
```

## Common texture types

| Type | Prompt keywords | Use case |
| --- | --- | --- |
| Grass | grass, lawn, meadow, top-down | Ground, terrain |
| Stone | stone, rock, cobblestone, pebbles | Paths, walls, floors |
| Wood | wooden planks, boards, bark, timber | Buildings, furniture |
| Metal | steel, iron, rust, brushed metal | Sci-fi, industrial |
| Brick | brick wall, red brick, old brick | Buildings |
| Sand | sand, desert, beach sand | Terrain, beaches |
| Water | water surface, stylized water | (often shader-based) |
| Fabric | cloth, fabric, linen, canvas | Characters, furniture |

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
