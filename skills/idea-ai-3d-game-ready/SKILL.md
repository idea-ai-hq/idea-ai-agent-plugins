---
name: idea-ai-3d-game-ready
description: >-
  Generate game-ready 3D models with idea.ai: optimized polycounts via remesh,
  style-matched textures via retexture, and humanoid rigging and animation. Exports
  GLB and FBX with Unity and Godot import notes. Use when the user asks for game
  character models, optimized 3D assets, or rigged and animated models for their
  game engine.
when-to-use:
  - game-ready 3D model
  - character model for Unity
  - Godot 3D character
  - rigged character
  - animated 3D character
  - optimized game model
  - low-poly game asset
---

# Game-ready 3D models with idea.ai

Generate optimized 3D models for game engines using the `idea-ai` MCP server.
Includes poly budget management via remesh, style matching via retexture, and
humanoid rigging and animation.

Every tool requires a paid idea.ai subscription. **Confirm before expensive
multi-step chains** (create + rig + animate = multiple charges).

## Poly budgets

| Platform | Characters | Props | Environment |
| --- | --- | --- | --- |
| Mobile | 3,000-10,000 | 500-2,000 | 1,000-5,000 |
| PC/Console | 20,000-100,000 | 2,000-10,000 | 5,000-50,000 |
| VR | 10,000-30,000 | 1,000-5,000 | 2,000-20,000 |

## Workflow

### 1. Create the base model

```
list_models   # filter to "3d" modality
get_model     # check options and styles
quote_cost
create_3d_model -> wait_for_generation -> get_generation
```

### 2. Optimize to poly budget

Use `remesh_3d_model` to hit target polycount:

```
quote_cost with remesh_3d_model
remesh_3d_model  # options.target_polycount = 15000
wait_for_generation -> get_generation
```

### 3. Style-match textures (optional)

Use `retexture_3d_model` to match the game's art style:

```
quote_cost with retexture_3d_model
retexture_3d_model  # prompt or styleImageUrl
wait_for_generation -> get_generation
```

Options:
- **prompt**: "low-poly stylized, cel-shaded, vibrant colors"
- **styleImageUrl**: URL of a reference image showing the target style

### 4. Rig for animation (humanoid/biped only)

**Note**: Rigging works for humanoid/biped characters only.

```
quote_cost with rig_3d_model
rig_3d_model -> wait_for_generation -> get_generation
```

Returns:
- Rigged GLB with skeleton
- FBX version
- Basic walk/run animation clips

### 5. Add animations

```
list_animation_moves   # see available: walk, run, idle, jump, attack, etc.
quote_cost with animate_3d_model
animate_3d_model  # pass actionId array for animations
wait_for_generation -> get_generation
```

### 6. Download exports

Save both GLB and FBX:

```bash
curl -o models/character.glb "<glb_url>"
curl -o models/character.fbx "<fbx_url>"
```

## Unity integration

### Import settings

1. Drag GLB/FBX into Assets folder
2. Select the model, in Inspector:
   - **Model tab**: Scale Factor = 1 (adjust if needed)
   - **Rig tab**: Animation Type = Humanoid (for rigged characters)
   - **Animation tab**: Import animations, set loop for idle/walk/run
3. Click Apply

### Using the model

```csharp
using UnityEngine;

public class CharacterController : MonoBehaviour
{
    private Animator animator;
    
    void Start()
    {
        animator = GetComponent<Animator>();
    }
    
    void Update()
    {
        float speed = Input.GetAxis("Vertical");
        animator.SetFloat("Speed", Mathf.Abs(speed));
        
        if (Input.GetButtonDown("Jump"))
        {
            animator.SetTrigger("Jump");
        }
    }
}
```

### Animator Controller setup

1. Create Animator Controller
2. Add states: Idle, Walk, Run, Jump
3. Add transitions with Speed parameter
4. Assign to character's Animator component

## Godot integration

### Import settings

1. Place GLB in project folder
2. Double-click to open import settings:
   - **Root Type**: Usually leave as default
   - **Skeleton**: Ensure bones are imported
   - **Animations**: Import all clips

### Using the model

```gdscript
extends CharacterBody3D

@onready var animation_player = $AnimationPlayer
@onready var animation_tree = $AnimationTree

var speed = 5.0

func _physics_process(delta):
    var input_dir = Input.get_vector("left", "right", "forward", "back")
    var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    
    if direction:
        velocity.x = direction.x * speed
        velocity.z = direction.z * speed
        animation_tree.set("parameters/blend_position", velocity.length() / speed)
    else:
        velocity.x = move_toward(velocity.x, 0, speed)
        velocity.z = move_toward(velocity.z, 0, speed)
        animation_tree.set("parameters/blend_position", 0)
    
    move_and_slide()
```

### Animation Tree setup

1. Add AnimationTree node
2. Set Tree Root to BlendSpace1D or StateMachine
3. Add animations: Idle at 0, Walk at 0.5, Run at 1.0
4. Connect blend parameter to movement speed

## Cost planning

A full character with rigging and multiple animations involves several paid calls.
Quote the total upfront:

> "Here's the cost breakdown for a game-ready character:
> - Base model: X coins
> - Remesh to 15K polys: Y coins
> - Rigging: Z coins
> - 3 animation sets (idle, walk, run): W coins each
>
> Total: approximately N coins. Shall I proceed?"

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
