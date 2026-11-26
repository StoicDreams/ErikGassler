<webui-data data-page-title="Drawing Shapes Without Meshes" data-page-subtitle="How Fabric Engine renders exact shapes on the GPU"></webui-data>
<webui-data data-page-description="How Fabric Engine draws models without polygon meshes: each pixel's ray is solved exactly against the model's shapes, with a voxel look for pixel art."></webui-data>
<webui-data data-page-next-page='{"name":"Fabric Engine","href":"/fabric-engine"}'></webui-data>

<webui-pinned-side>
<webui-page-segment elevation="10">

Most 3D engines draw triangles. A model is a mesh of thousands of them, built in a modeling tool, and the GPU fills in each one. [Fabric Engine](/fabric-engine), the Rust engine I'm building for [Wyrdloom Studios](https://www.wyrdloom.com), draws no triangle meshes for its models. Every model is a small tree of mathematical shapes, and the GPU solves each shape's exact surface for every pixel.

This article explains how that works, and why it suits the stylized 3D pixel-art look of Wyrdloom's first game, Faryn. The engine's code is private, so this is a walk through the ideas rather than the source.

</webui-page-segment>

<webui-page-segment slot="side" elevation="10">

### See it in action

The first development video gives a very early look at Fabric Engine.

<webui-youtube video="Gn99fCoEPdM" label="Fabric Engine introduction video" class="my-2"></webui-youtube>

<webui-link href="/fabric-engine" start-icon="cube">How Fabric Engine works</webui-link>

</webui-page-segment>

## Models are trees of shapes

<webui-page-segment elevation="10">

A Fabric model is a tree of nodes. Each node has a position and rotation relative to its parent, optional animation with limits, and a material: color, roughness, metalness, index of refraction, subsurface scattering, emission, edge rounding, and animated procedural noise. A node can also have a blend radius, which smooths its joint with its parent.

Each node is one of eight shapes: a box (called a cuboid in the editor), an ellipsoid, a cylinder, a pyramid, a cone, a bowl, a pipe, or a hollow box. A character might be an ellipsoid head on a rounded box body, with cylinders for limbs. Changing a model in the Fabric Creator editor means changing numbers, such as a size, an offset, or a rounding, not reshaping a mesh.

</webui-page-segment>

## Step 1: find candidate shapes

<webui-page-segment elevation="10">

Each shape is bounded, and the shapes are grouped into trees. Each model has its own tree in model space, which is refit when the model animates. Each chunk of the tile world has a tree over its tiles. A tree over the whole visible scene, rebuilt on the GPU each frame, joins the chunks and the moving models. A camera ray walks these trees, so it only tests the shapes it could reach.

There are no polygons and no vertex buffers for the models. Nothing is rasterized to draw them.

</webui-page-segment>

## Step 2: solve the exact surface per pixel

<webui-page-segment elevation="10">

The primary pass casts one ray per pixel, through the pixel's centre, in a compute shader. For each candidate shape, it:

1. **Moves the ray into the shape's own space.** The ray is transformed by the node's inverse position and rotation, so each shape can be solved as if it sat at the origin, unrotated.
2. **Solves the intersection exactly.** Each shape has its own closed-form solution. For an ellipsoid, dividing the ray by the shape's three radii turns it into a unit sphere, so the hit is the smaller root of a quadratic equation. A box uses the slab method: find where the ray enters and leaves each pair of faces, and take the latest entry. Cylinders, cones, pyramids, bowls, pipes, and hollow boxes each have their own solution, and the hollow ones also handle the space inside.
3. **Finds the normal from the shape's math.** For an ellipsoid, the normal is the hit point divided by the square of each radius. Rounded edges blend the normal near the rim.
4. **Keeps the nearest hit.** Among all the shapes the ray reaches, the closest one wins. A ray that misses everything shows what is behind it.
5. **Records the hit.** The pass stores the hit point, its normal, its material, and the node it came from. Later passes read those values, and the editor reads the node to know what is under the cursor, so picking needs no extra pass.

Most of the shapes are solved exactly, with no stepping. There are two places where a ray does step along itself. A joint smoothed with a blend radius groups its nodes into a cluster, and the ray is sphere-traced against the cluster's smoothed distance function. The voxel look also steps from cell to cell near a surface. Everywhere else, the engine uses the exact solution, which costs a few operations and gives the exact answer.

</webui-page-segment>

## Step 3: a voxel look for pixel art

<webui-page-segment elevation="10">

Faryn's look is 3D pixel art, with the scene appearing to be built from small cubes. Each node carries its own voxel grid. The grid follows the node's position and rotation, so a moving or turning part carries its voxels with it instead of shimmering.

1. **Each cell is filled or empty.** A cell is filled when the node's distance function at the cell's centre is inside the surface. Near a joint, the grid's orientation blends between the connected nodes.
2. **Each filled cell is drawn as a rounded box**, slightly enlarged so that neighbouring cells overlap and leave no gaps.
3. **The primary pass records which voxel each pixel hit.** A later pass averages the colour, normal, and light of the pixels that hit each voxel, so every voxel takes a colour and a lighting value from the image.
4. **The voxel pass draws the cubes** at the window's resolution, with depth testing, over the rest of the scene.

Cell size is set for the whole scene and can be overridden per model. When the voxel look is off, the engine skips these steps, so it costs nothing.

</webui-page-segment>

## Lighting the same shapes

<webui-page-segment elevation="10">

The lighting passes trace rays against the same shapes, using the same intersection code. One set of shape definitions serves drawing, lighting, and picking.

- **Sun.** Shadow rays head toward the sun. Each one spreads into a small cone with distance, which softens the shadow edges.
- **Point lights.** Emissive nodes that are bright enough become point lights. Every light is added, and only the brightest casts a shadow.
- **Indirect light.** The engine uses irradiance probe grids around the camera, in the style of DDGI. Each probe traces 64 rays in fixed directions, spread evenly over the sphere, and blends its results over several frames. A depth histogram in each probe keeps light from leaking through walls.
- **Reflections.** Smooth surfaces get mirror-like reflection rays. Rough surfaces use the probes and the sky instead.

Nothing in a frame is random, so a still camera renders the same image each time and nothing flickers.

</webui-page-segment>

## Trade-offs

<webui-page-segment elevation="10">

This approach fits a game built from simple, stylized shapes. It would be the wrong choice for detailed, organic models, where meshes are the better tool. The engine still has a vertex layout for polygon meshes, but nothing draws with it today.

What it gives Fabric:

- **No meshes to build or store.** A model is a short list of numbers, which keeps models small and easy to edit, version, and animate.
- **Exact surfaces at any distance.** There is no level of detail to manage for the shapes themselves, because there are no triangles to simplify. Baked simpler versions are used only for distant tile and moving models.
- **One source of truth.** Rendering, lighting, and editor picking all use the same shape definitions.

</webui-page-segment>

## Keeping shaders safe

<webui-page-segment elevation="10">

With most of the engine's work in WGSL shaders, a shader error is as serious as a Rust error. The engine's shader passes are parsed and validated with naga as part of `cargo test`, so a broken shader fails the test instead of crashing the game.

You can see an early look at the engine in the [first development video](https://www.youtube.com/watch?v=Gn99fCoEPdM), and follow along on [Wyrdloom Studios' YouTube channel](https://www.youtube.com/@wyrdloom).

</webui-page-segment>

</webui-pinned-side>
