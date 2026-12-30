---
name: idea-ai-3d-printing
description: >-
  Generate decorative 3D-printable models with idea.ai: figurines, miniatures,
  sculptures, and display pieces. Uses print-optimized models (meshy_7_5_print,
  meshy_7_1_print, hi3d_3_0_print, idol_max_print, seed3d_3_0_print) which require
  an image input—generate a reference image first. Converts to STL/3MF locally,
  checks watertightness, and suggests print settings. Use for decorative prints;
  see idea-ai-functional-3d-print for engineering parts.
when-to-use:
  - 3D print a figurine
  - printable miniature
  - 3D printed sculpture
  - decorative 3D print
  - tabletop miniature
  - display piece
  - 3D print character
  - collectible figure
---

# Decorative 3D printing with idea.ai

Generate 3D-printable figurines, miniatures, and decorative models using the
`idea-ai` MCP server with print-optimized models. This skill is for decorative
and artistic prints—for functional engineering parts, use `idea-ai-functional-3d-print`.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Available print models

All print-optimized models use **imageTo3D** (require a reference image):

| Model | Notes |
| --- | --- |
| `meshy_7_5_print` | High detail figurines |
| `meshy_7_1_print` | Good general purpose |
| `hi3d_3_0_print` | High fidelity |
| `idol_max_print` | Character-focused |
| `seed3d_3_0_print` | Detailed sculptures |

For **textTo3D** (no image required), use `carbonite_1_0` or `hyper3d_gen2`, but
note these are general-purpose, not print-optimized.

## Workflow

### 1. Generate a reference image (if needed)

If the user doesn't have a reference image, create one first:

```
list_models   # find an image model
quote_cost    # for the reference image
create_image -> wait_for_generation -> get_generation
```

Prompt tips for 3D-printable reference images:
- Clear silhouette, no complex overlapping parts
- Solid base or clear standing pose
- Avoid thin floating elements
- Good for: "character standing pose, clear silhouette, white background"

### 2. Choose print model and verify

```
get_model   # e.g., meshy_7_5_print
```

Confirm the model accepts image input and check available options.

### 3. Quote and generate

```
quote_cost   # with your image and options
create_3d_model -> wait_for_generation -> get_generation
```

### 4. Optional: adjust the mesh

```
remesh_3d_model   # reduce polycount if needed for slicer performance
```

### 5. Download and convert locally

The MCP returns GLB format. Convert to STL or 3MF for slicers:

**Using trimesh (Python):**
```python
import trimesh

mesh = trimesh.load('model.glb')
# Scale to desired size in mm (e.g., 50mm tall)
current_height = mesh.bounds[1][2] - mesh.bounds[0][2]
scale_factor = 50.0 / current_height
mesh.apply_scale(scale_factor)

mesh.export('model.stl')
# or for 3MF (better for multi-part)
mesh.export('model.3mf')
```

**Using Blender CLI:**
```bash
blender --background --python-expr "
import bpy
bpy.ops.import_scene.gltf(filepath='model.glb')
bpy.ops.export_mesh.stl(filepath='model.stl')
"
```

### 6. Verify printability

Check the mesh before printing:

```python
import trimesh

mesh = trimesh.load('model.stl')

# Check watertight (manifold)
print(f"Watertight: {mesh.is_watertight}")

# Check volume (should be positive)
print(f"Volume: {mesh.volume:.2f} mm³")

# Check for degenerate faces
print(f"Degenerate faces: {len(mesh.degenerate_faces)}")

# Bounding box
print(f"Size: {mesh.bounds[1] - mesh.bounds[0]} mm")
```

**Report issues honestly:**
- If not watertight: "The mesh has holes. Your slicer may auto-repair, or you can
  use Meshmixer/Blender to fix manually."
- If thin walls detected: "Some areas may be too thin to print reliably."
- Never claim guaranteed printability—always recommend a slicer preview.

### 7. Suggest print settings

Based on the model type:

| Print type | Layer height | Infill | Supports |
| --- | --- | --- | --- |
| Detailed figurine | 0.1-0.12mm | 15-20% | Yes, tree supports |
| Miniature (28mm) | 0.08-0.1mm | 10-15% | Yes |
| Large display | 0.16-0.2mm | 10-15% | Yes |
| Simple shape | 0.2mm | 20% | As needed |

Suggested materials:
- **PLA**: Easy, good detail, most common
- **Resin**: Best detail for miniatures (SLA/MSLA printer)
- **PETG**: More durable than PLA

## Example

User: "3D print a dragon miniature for my tabletop game."

1. Generate reference image: "fantasy dragon, side view, wings folded, standing pose,
   clean silhouette, white background"
2. `get_model` → verify meshy_7_5_print options
3. `quote_cost` → "Creating the 3D model costs X coins. Proceed?"
4. `create_3d_model` with the reference image → `wait_for_generation`
5. Download GLB, convert to STL, scale to 40mm height
6. Check: "Mesh is watertight. Dimensions: 32×25×40mm"
7. Suggest: "Print at 0.1mm layer height, 15% infill, tree supports for wings.
   PLA works well; resin for maximum detail."

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
