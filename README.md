# Project Voxin 
*By Lucas Axberg, Tim Hedlund and Anton Lennström*

A GPU-accelerated, raytraced voxel engine written in Rust and WGPU. Project Voxin features the ability to convert standard 3D models (`.glb` / `.obj`) into voxel environments in real-time, rendering them with advanced compute shaders and storing them in an ultra-optimized, bit-packed format.

## Developers

| Name | Links |
| :--- | :--- |
| **Tim Hedlund** | [LinkedIn](https://www.linkedin.com/in/anton-lennstr%C3%B6m/) • [Email](mailto:timhedl@kth.se) |
| **Lucas Axberg** | [LinkedIn](https://www.linkedin.com/in/anton-lennstr%C3%B6m/) • [Email](mailto:laxberg@kth.se) |
| **Anton Lennström** | [LinkedIn](https://www.linkedin.com/in/anton-lennstr%C3%B6m/) • [Email](mailto:antonlen@kth.se) |

---

## Showcase

![Combining Models Showcase](showcase-images/A-Castles-Story.png) 

![Combining Models Showcase](showcase-images/Combining-Models.png) 

![Combining Models Showcase](showcase-images/Stunning-Landscape.png) 

## Features

* **Raytraced Rendering:** Custom WGSL compute shaders perform raycasting through the voxel grid using a hybrid DDA & stack-based SVO traversal.

* **Advanced Lighting:** Features directional shadows, procedural sky, and physically-based Voxel Ambient Occlusion (AO) using custom neighborhood masking.

* **Procedural Worldgen:** Ability to generate infinite worlds and dynamically place imported 3D models directly into the scene.

* **Modern Model Parsing:** Full support for `.glb` (glTF 2.0) including Scene Graph traversal, transforms, and `.obj` fallback.

* **Smart Texturing:** Extracts base colors, UV maps, and flat PBR colors, handling sRGB to Linear color space conversions natively.

* **Seamless Mesh Compositing:** Allows multiple independent 3D models to be parsed, loaded, and seamlessly integrated into the same unified environment.

* **Ultra-Optimized Storage:** Leverages the underlying Sparse Voxel Octree structure and custom compression to achieve exceptionally small file sizes when saving parsed models.

* **High Performance:** Uses `glam` for SIMD-accelerated CPU math and highly packed bitwise data structures to heavily reduce VRAM usage.

## Run Instructions

### Prerequisites
* Rust toolchain (latest stable)
* A GPU compatible with Vulkan/Metal/DX12 (WGPU support)

### Running the Engine
Clone the repository and run via Cargo:
```bash
git clone https://github.com/IndaPlus25/laxberg-timhedl-antonlen-project.git

cd laxberg-timhedl-antonlen-project

cargo run --release
```

If using wsl we have had issues getting it to run normally, try this:
```bash
git clone https://github.com/IndaPlus25/laxberg-timhedl-antonlen-project.git

cd laxberg-timhedl-antonlen-project

WGPU_BACKEND=dx12 cargo run --release
```

## For testing

For testing our showcase models, run these commands (make sure to use clear):
```bash
parse showcase/future_train_glb.glb 100

parse showcase/medival_book_obj/medival_book.obj 200

parse showcase/winter_scene_obj/Low_Poly_Winter_Scene.obj 75

load showcase/op_winter_house.bin

load showcase/op_mountain_landscape.bin

load showcase/op_medival_book.bin

load showcase/op_future_train.bin

load showcase/op_bugatti.bin

worldgen on

change_color b 1 1 1 0.4
```

## License
MIT License
