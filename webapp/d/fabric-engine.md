<webui-data data-page-title="Fabric Engine" data-page-subtitle="A 3D engine and world-building suite in Rust"></webui-data>
<webui-data data-page-description="Fabric Engine is a 3D engine and world-building suite in Rust and WGSL, drawing models as exact mathematical shapes on the GPU for a stylized 3D pixel-art look."></webui-data>
<webui-data data-page-next-page='{"name":"Projects","href":"/projects"}'></webui-data>

<webui-pinned-side>
<webui-page-segment elevation="10">

Fabric Engine is the custom 3D game engine and world-building suite I'm building from the ground up in Rust and WGSL at my studio, [Wyrdloom Studios](https://www.wyrdloom.com). I started it in February 2026, and it is in early development.

It powers **Faryn**, the studio's first game: an action-adventure inspired by the 8-bit and 16-bit classics, with modern graphics and controls. The game is the engine's proving ground, so every engine feature is built for, and tested against, a real product.

</webui-page-segment>

## What makes it different

<webui-cards card-width="340">
    <webui-card name="Models built from math, not meshes" avatar="function" theme="primary">
        Each model is a tree of nodes, and each node is a shape: a box, ellipsoid, cylinder, cone, pyramid, bowl, pipe, or hollow box. The GPU draws every node by solving the exact ray intersection with its shape for each ray the camera casts. There are no polygon meshes, and most surfaces are solved exactly rather than marched.
    </webui-card>
    <webui-card name="A stylized 3D pixel-art look" avatar="cube" theme="primary">
        Every visible voxel of a model's surface is listed from its shape, moves and turns with the shape, and is drawn as a cube, lit from the world around it. The result is a tilt-shift, 3D pixel-art style built for Faryn, rather than a general-purpose look.
    </webui-card>
    <webui-card name="An editor as well as an engine" avatar="wrench" theme="primary">
        Fabric Creator is the desktop editor built on the engine, for building models, node hierarchies, scenes, tile maps, worlds, text, and characters, with on-screen handles and picking of whatever is under the cursor.
    </webui-card>
</webui-cards>

## How a frame is rendered

<webui-page-segment elevation="10">

Fabric uses deferred rendering, as a chain of GPU passes:

1. **Primary visibility:** a compute pass casts one exact ray per traced pixel against each node's real shape, recording the hit's position, normal, material, and node. The trace resolution is a pixel budget, so a game can choose a coarse one for its look (Faryn traces at 240 rows).
2. **Global illumination:** two cascades of irradiance probes around the camera, traced in fixed directions and updated over several frames, so indirect light settles without noise.
3. **Voxel light:** each listed voxel's light is worked out from rays cast from the voxel itself, kept per voxel in a light store, and eased in over a fraction of a second, so it is the same from every view.
4. **Shadows and reflections:** ray-traced sun shadows with soft edges, and mirror-like reflections on smooth surfaces. A reflection that hits a voxel already in the light store takes its stored light, with no shadow rays of its own.
5. **Voxel look:** every visible voxel of the shapes around the camera is drawn as a cube at the window's resolution, with depth testing. The voxel cache draws the rest, such as water, glass, and actors. Supersampling, from 1 to 2, can draw the finished picture larger first to smooth the cube edges.
6. **Resolve and post-processing:** applies temporal anti-aliasing, bloom, tilt-shift, exposure, and tonemapping, and composites the final frame with the editor's overlays.

For a deeper walk through the shape and voxel passes, read [Drawing Shapes Without Meshes](/blogs/fabric-engine-shapes-without-meshes).

Large tile-map worlds are stored as a grid of cells, grouped into bricks, so a frame only tests the cells near the camera.

</webui-page-segment>

## Engineering highlights

<webui-page-segment elevation="10">

- **Materials per node:** color, roughness, metalness, index of refraction, subsurface scattering, emission, and animated procedural noise, with parent-relative transforms and animation limits on every node.
- **Rendering on its own thread:** the render loop runs separately from the window's event loop, paced to 60 frames per second or unlocked.
- **Modular design:** seven Rust crates, for core types, events, GPU pipelines, shaders, backgrounds, the engine runtime, and the Creator editor.
- **Shaders tested like code:** the engine's shader passes are parsed and validated with naga in `cargo test`, so a shader error fails the build instead of the running game.
- **Built on** wgpu for GPU access and winit for windows and input.
- Developed in small, tested steps, using the continuous delivery practices from my book, [CASE](/blogs/book_published_for_case_continuous_agile_software_engineering).

</webui-page-segment>

## Why it matters for my work

<webui-page-segment elevation="10">

Fabric Engine is where I do my most demanding engineering: designing a system architecture from scratch, working directly with the GPU, and keeping performance high as features grow. It is the same approach I've brought to the companies I've worked for, from re-architecting a slow reporting service at Microsoft to building a reporting portal held to under 100 ms per request. See my [experience](/experience) for the full record.

</webui-page-segment>

<webui-page-segment slot="side" elevation="10">

### See it in action

The first development video gives a very early look at the engine.

<webui-youtube video="Gn99fCoEPdM" label="Fabric Engine introduction video" class="my-2"></webui-youtube>

### Follow the project

<webui-flex gap="2" wrap>
    <webui-link href="https://www.wyrdloom.com" target="_blank" start-icon="globe">Wyrdloom Studios</webui-link>
    <webui-link href="https://www.youtube.com/@wyrdloom" target="_blank" start-icon="youtube">Wyrdloom on YouTube</webui-link>
    <webui-link href="https://www.linkedin.com/in/erikgassler" target="_blank" start-icon="linkedin">Follow me on LinkedIn</webui-link>
</webui-flex>

</webui-page-segment>

</webui-pinned-side>
