---
name: idea-ai-3d-web-ar
description: >-
  Generate lightweight 3D models optimized for web and AR with idea.ai. Creates
  low-poly models via remesh, exports optimized GLB for Three.js or model-viewer,
  and provides embed code. USDZ for iOS AR requires local conversion tools. Use
  when the user asks for web-ready 3D, AR models, or interactive 3D for websites.
when-to-use:
  - 3D model for website
  - web-ready 3D
  - AR model
  - model-viewer embed
  - three.js model
  - interactive 3D for web
  - low-poly for web
  - 3D product viewer
---

# Web and AR 3D models with idea.ai

Generate lightweight 3D models optimized for web and AR experiences using the
`idea-ai` MCP server. Creates low-poly models suitable for Three.js, `<model-viewer>`,
and AR Quick Look.

Every tool requires a paid idea.ai subscription. Never spend coins without the
user's request.

## Workflow

### 1. Create the base model

```
list_models   # filter to "3d" modality
get_model     # check options
quote_cost
create_3d_model -> wait_for_generation -> get_generation
```

### 2. Optimize polycount with remesh

Web/AR models need low polycounts for performance:

| Use case | Target polys | File size |
| --- | --- | --- |
| Mobile AR | 10,000-30,000 | < 2 MB |
| Web viewer | 30,000-100,000 | < 5 MB |
| Desktop web | 100,000-500,000 | < 10 MB |

```
quote_cost with remesh_3d_model
remesh_3d_model  # options.target_polycount = 25000
wait_for_generation -> get_generation
```

### 3. Download optimized GLB

```bash
curl -o public/models/product.glb "<result_url>"
```

GLB is the standard format for web 3D—it's a binary glTF that includes geometry,
materials, and textures in one file.

### 4. Further optimization (optional)

For maximum performance, compress with gltf-transform:

```bash
npx gltf-transform optimize product.glb product-optimized.glb --compress draco
```

Or using glTF Pipeline:

```bash
npx gltf-pipeline -i product.glb -o product-draco.glb --draco.compressionLevel 7
```

### 5. Embed with model-viewer

Google's `<model-viewer>` is the easiest way to add interactive 3D:

```html
<!-- Add to <head> -->
<script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.4.0/model-viewer.min.js"></script>

<!-- Embed the model -->
<model-viewer
  src="/models/product.glb"
  alt="Product 3D model"
  camera-controls
  touch-action="pan-y"
  auto-rotate
  ar
  ar-modes="webxr scene-viewer quick-look"
  style="width: 100%; height: 400px;"
>
  <button slot="ar-button" style="...">View in AR</button>
</model-viewer>
```

**model-viewer features:**
- `camera-controls`: Mouse/touch orbit
- `auto-rotate`: Spin animation
- `ar`: Enable AR button on supported devices
- `ar-modes`: WebXR, Scene Viewer (Android), Quick Look (iOS)

### 6. Embed with Three.js

For custom experiences:

```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const controls = new OrbitControls(camera, renderer.domElement);

const loader = new GLTFLoader();
loader.load('/models/product.glb', (gltf) => {
  scene.add(gltf.scene);
  
  // Center and scale
  const box = new THREE.Box3().setFromObject(gltf.scene);
  const center = box.getCenter(new THREE.Vector3());
  gltf.scene.position.sub(center);
  
  const size = box.getSize(new THREE.Vector3());
  const maxDim = Math.max(size.x, size.y, size.z);
  camera.position.z = maxDim * 2;
});

// Lighting
scene.add(new THREE.AmbientLight(0xffffff, 0.5));
const dirLight = new THREE.DirectionalLight(0xffffff, 1);
dirLight.position.set(5, 5, 5);
scene.add(dirLight);

function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
}
animate();
```

### 7. iOS AR with USDZ (optional)

iOS AR Quick Look requires USDZ format. GLB→USDZ conversion requires local tools:

**If Reality Converter is available (macOS):**
```bash
# Reality Converter CLI (Xcode Command Line Tools)
xcrun usdconvert product.glb product.usdz
```

**If usdzconvert is available:**
```bash
usdzconvert product.glb product.usdz
```

**If no conversion tool is available:**
Explain to the user: "USDZ conversion for iOS AR requires Apple's Reality Converter
(macOS) or usdzconvert tool. The GLB works for Android AR via Scene Viewer and
WebXR on supported browsers. For iOS Quick Look, you'll need to convert on a Mac
or use a cloud conversion service."

**Add USDZ to model-viewer:**
```html
<model-viewer
  src="/models/product.glb"
  ios-src="/models/product.usdz"
  ar
  ar-modes="webxr scene-viewer quick-look"
>
</model-viewer>
```

## Performance tips

- **Texture size**: Resize textures to 1024×1024 or 512×512 for mobile
- **Draw calls**: Merge meshes where possible
- **LOD**: Consider multiple detail levels for complex scenes
- **Lazy loading**: Load 3D only when in viewport

```javascript
// Lazy load with Intersection Observer
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      loadModel();
      observer.disconnect();
    }
  });
});
observer.observe(document.querySelector('#model-container'));
```

## Errors

- `paid_subscription_required`: the account has no paid idea.ai subscription.
  Tell the user and share the subscription link from the error.
- Insufficient coins or rejected generation: report the error. Never automatically
  retry a coin-spending call.
- Authentication required: ask the user to sign in through the client's flow.
