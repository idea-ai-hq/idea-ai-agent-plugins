---
name: idea-ai-functional-3d-print
description: >-
  Generate functional, engineering-style 3D-printable parts with idea.ai: brackets,
  mounts, enclosures, clips, adapters, and replacement parts. Uses carbonite_1_0
  (expensive at ~25,000 coins—always quote and confirm). Gathers a detailed spec
  first, generates with precise engineering prompts, converts locally, and verifies
  dimensions. For decorative prints like figurines, use idea-ai-3d-printing instead.
when-to-use:
  - functional 3D print
  - print a bracket
  - mount for my project
  - enclosure
  - clip
  - adapter
  - replacement part
  - engineering part
  - 3D print a holder
  - custom mounting bracket
---

# Functional 3D printing with idea.ai

Generate functional engineering parts using the `idea-ai` MCP server with the
`carbonite_1_0` model. This skill is for brackets, mounts, enclosures, clips,
adapters, and replacement parts—for decorative figurines and miniatures, use
`idea-ai-3d-printing` instead.

**carbonite_1_0 is expensive (~25,000 coins per generation).** Always quote the
cost and get explicit user confirmation before generating. Never retry automatically.

## Model capabilities

```
get_model   # model: carbonite_1_0
```

Based on live `get_model`:
- **Modes**: textTo3D and imageTo3D
- **Image input**: One PNG/JPEG/WebP up to 20 MB
- **Prompt limit**: 1500 characters
- **Price**: ~25,000 coins per generation

## Workflow

### 1. Gather a detailed spec

Before generating, collect all requirements:

| Requirement | Questions to ask |
| --- | --- |
| **Function** | What does the part do? What does it attach to? |
| **Key dimensions** | Overall size in mm (L×W×H)? |
| **Holes** | Diameter(s)? Positions? Through or blind? |
| **Wall thickness** | Minimum walls? (typically 1.2-2mm for FDM) |
| **Tolerances** | Clearances for fits? (0.2-0.4mm typical for FDM) |
| **Mating parts** | What does it connect to? Screw sizes? |
| **Material** | PLA, PETG, ABS, or nylon? (affects design) |
| **Printer bed** | Maximum print size? |

Accept a sketch, photo, or reference image if the user provides one.

### 2. Consider alternatives first

For simple geometric parts, offer to write parametric code instead of spending
coins:

> "This bracket is a simple L-shape with screw holes. I can generate it with
> OpenSCAD or build123d for free and you'll get exact dimensions. Or I can use
> idea.ai's carbonite_1_0 for a more organic shape at ~25,000 coins. Which do
> you prefer?"

**OpenSCAD example:**
```openscad
// Simple L-bracket
difference() {
  union() {
    cube([40, 20, 3]);  // Base
    cube([3, 20, 30]);  // Upright
  }
  // Mounting holes
  translate([10, 10, -1]) cylinder(h=5, d=4.2, $fn=32);
  translate([30, 10, -1]) cylinder(h=5, d=4.2, $fn=32);
  translate([1.5, 10, 20]) rotate([0, 90, 0]) cylinder(h=5, d=4.2, $fn=32);
}
```

**build123d example:**
```python
from build123d import *

with BuildPart() as bracket:
    with BuildSketch():
        Rectangle(40, 20)
    extrude(amount=3)
    with BuildSketch(Plane.XZ.offset(10)):
        Rectangle(3, 30, align=(Align.MIN, Align.MIN))
    extrude(amount=20)
    # Add holes...

bracket.part.export_stl("bracket.stl")
```

### 3. Write a precise engineering prompt

If using carbonite_1_0, craft a prompt within 1500 characters that specifies:
- Exact geometry and dimensions
- Feature positions and sizes
- Functional requirements
- No decorative elements

**Good prompt example:**
```
Rectangular mounting bracket, 50mm long, 25mm wide, 3mm thick base plate.
Vertical wall 30mm tall, 3mm thick, at one end. Two M4 through holes (4.2mm
diameter) in base, centered 12mm from each end. One M4 hole in vertical wall,
centered, 20mm from base. All corners have 2mm fillets. Flat surfaces, no
decoration, designed for FDM 3D printing.
```

**Bad prompt** (too vague):
```
A bracket for mounting stuff
```

### 4. Quote and confirm

```
quote_cost   # Will show ~25,000 coins
```

**Explicitly confirm before proceeding:**
> "Generating this part with carbonite_1_0 will cost approximately 25,000 coins.
> This is a significant cost. Confirm you want to proceed?"

### 5. Generate

```
create_3d_model -> wait_for_generation -> get_generation
```

If using an image input:
- `create_upload` → PUT the image → `get_upload` until ready
- Pass the uploadId to `create_3d_model`

### 6. Convert and scale locally

The MCP returns GLB. Convert to STL/3MF and scale to specified dimensions:

```python
import trimesh

mesh = trimesh.load('part.glb')

# Scale to target dimensions (e.g., 50mm length)
current_length = mesh.bounds[1][0] - mesh.bounds[0][0]
target_length = 50.0  # mm
scale_factor = target_length / current_length
mesh.apply_scale(scale_factor)

mesh.export('part.stl')
```

### 7. Verify against spec

Compare the result to the original spec:

```python
import trimesh

mesh = trimesh.load('part.stl')
bounds = mesh.bounds[1] - mesh.bounds[0]

print(f"Dimensions: {bounds[0]:.1f} × {bounds[1]:.1f} × {bounds[2]:.1f} mm")
print(f"Watertight (manifold): {mesh.is_watertight}")
print(f"Volume: {mesh.volume:.1f} mm³")

# Check for thin walls (approximate)
# This requires more sophisticated analysis
```

**Report deviations honestly:**
- "Actual dimensions: 49.2 × 24.8 × 32.1 mm (target was 50 × 25 × 30)"
- "The mesh is watertight and suitable for slicing."
- "Note: Hole positions are approximate. Verify in your slicer or CAD."

### 8. Flag potential issues

Check and report:
- **Not watertight**: "Mesh has holes. May need repair in Meshmixer."
- **Thin walls**: "Some walls appear thin (<1mm). May not print reliably."
- **Overhangs**: "Large overhangs detected. Supports will be needed."

### 9. Suggest print settings

| Part type | Layer | Walls | Infill | Material |
| --- | --- | --- | --- | --- |
| Structural bracket | 0.2mm | 3-4 | 40-60% | PETG/ABS |
| Enclosure | 0.2mm | 2-3 | 20-30% | PLA/PETG |
| Clip/snap fit | 0.16mm | 3 | 30% | PETG (flexibility) |
| High-stress part | 0.2mm | 4+ | 60-100% | ABS/Nylon |

**Print orientation**: Suggest the strongest orientation for the part's load direction.

**Important disclaimer:**
> "This is a mesh output, not parametric CAD. Dimensions are approximate. For
> tight-tolerance fits (press fits, bearing seats), I recommend verifying critical
> dimensions in CAD software and adjusting if needed. Consider test-printing a
> tolerance test piece first."

## Example

User: "I need a bracket to mount a Raspberry Pi to a 2020 aluminum extrusion."

1. **Gather spec:**
   - Pi mounting holes: 58×49mm pattern, M2.5 (2.7mm holes)
   - 2020 extrusion: M4 T-nuts, slot is 6mm wide
   - Target: 70×60×15mm bracket, 3mm thick

2. **Offer alternative:**
   > "This is a relatively simple bracket. I can write OpenSCAD code for exact
   > dimensions for free, or use carbonite_1_0 for ~25,000 coins. The OpenSCAD
   > version will have precise hole positions."

3. If user chooses idea.ai:
   - Write engineering prompt (58×49 hole pattern, M4 slot mounting, dimensions)
   - `quote_cost` → "25,000 coins. Confirm?"
   - Generate, convert, scale to 70×60mm
   - Verify: "Dimensions: 70.1×59.8×15.2mm. Watertight. Hole positions are
     approximate—verify M2.5 holes align with your Pi before printing."

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call—especially at this price point.
- Authentication required: ask the user to sign in through the client's flow.
