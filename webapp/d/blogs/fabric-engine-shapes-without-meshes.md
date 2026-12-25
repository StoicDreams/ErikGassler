<webui-data data-page-title="Drawing Shapes Without Meshes" data-page-subtitle="How Fabric Engine's voxel version rendered exact shapes on the GPU"></webui-data>
<webui-data data-page-description="How Fabric Engine drew shapes without meshes before its overhaul: exact ray solves for the camera, then every visible voxel drawn and lit, for pixel art."></webui-data>
<webui-data data-page-next-page='{"name":"Faryn Demo","href":"/blogs/faryn-demo-on-steam"}'></webui-data>

<webui-pinned-side>
<webui-page-segment elevation="10">

*This describes the engine as it was in December 2026. I have since started a major overhaul toward more realistic visuals and animations, and Faryn is moving away from the voxel look covered here.*

Most 3D engines draw triangles. A model is a mesh of thousands of them, built in a modeling tool, and the GPU fills in each one. [Fabric Engine](/fabric-engine), the Rust engine I'm building for [Wyrdloom Studios](https://www.wyrdloom.com), drew no triangle meshes for its models. Every model is a small tree of mathematical shapes, and the GPU solves each shape's exact surface for every ray the camera casts. The game's picture was then drawn as small voxel cubes.

This article explains how that worked, and why it suited the stylized 3D pixel-art look that Wyrdloom's first game, Faryn, had at the time. The engine's code is private, so this is a walk through the ideas rather than the source.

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

Each shape is bounded, and the shapes are grouped into trees. Each model has its own tree in model space, which is refit when the model animates. The tile world is a grid of cells, grouped into bricks, and tile models have trees of their own. A tree over the whole visible scene joins them with the moving models. The scene's layout is packed again when it changes, and the trees are refit when shapes move. A camera ray walks these trees, so it only tests the shapes it could reach.

There are no polygons and no vertex buffers for the models. The voxel cubes described below are drawn with the GPU's rasterizer, but each one is made from a shape's surface, not from a mesh.

</webui-page-segment>

## Step 2: solve the exact surface per ray

<webui-page-segment elevation="10">

The primary pass casts one ray per traced pixel, through the pixel's centre, in a compute shader. For each candidate shape, it:

1. **Moves the ray into the shape's own space.** The ray is transformed by the node's inverse position and rotation, so each shape can be solved as if it sat at the origin, unrotated.
2. **Solves the intersection exactly.** Each shape has its own closed-form solution. For an ellipsoid, dividing the ray by the shape's three radii turns it into a unit sphere, so the hit is the smaller root of a quadratic equation. A box uses the slab method: find where the ray enters and leaves each pair of faces, and take the latest entry. Cylinders, cones, pyramids, bowls, pipes, and hollow boxes each have their own solution, and the hollow ones also handle the space inside.
3. **Finds the normal from the shape's math.** For an ellipsoid, the normal is the hit point divided by the square of each radius. Rounded edges blend the normal near the rim.
4. **Keeps the nearest hit.** Among all the shapes the ray reaches, the closest one wins. A ray that misses everything shows what is behind it.
5. **Records the hit.** The pass stores the hit point, its normal, its material, and the node it came from. Later passes read those values, and the editor reads the node to know what is under the cursor, so picking needs no extra pass.

Most of the shapes are solved exactly, with no stepping. There are two places where a ray does step along itself. A joint smoothed with a blend radius groups its nodes into a cluster, and the ray is sphere-traced against the cluster's smoothed distance function. The voxel look also steps from cell to cell near a surface. Everywhere else, the engine uses the exact solution, which costs a few operations and gives the exact answer.

The rays are not cast at the window's size. The trace resolution is a pixel budget, set as the rows of a 16:9 image, and Faryn traces at 240 rows. It decides how coarsely light and colour fall across the picture. It does not decide the voxels' edges. Those are drawn at the window's own resolution, and supersampling can draw the finished picture at up to twice the window's size a side to smooth them further.

</webui-page-segment>

## Step 3: a voxel look made from the shapes

<webui-page-segment elevation="10">

The look this version was built for is 3D pixel art, with the scene appearing to be built from small cubes. The earlier version took those cubes from the camera's rays: each ray that hit a voxel recorded it, and the cubes drawn were only the voxels some ray had found. That left holes in distant ground, where the rays were sparse. The current version takes the cubes from the shapes themselves.

1. **Each shape is listed once.** When a scene is packed, each shape's surface voxels are listed as templates, at seven voxel sizes. Each size is twice the last, and no voxel is wider than a tile.
2. **The list follows the camera.** Each frame, the tiles in a square that reaches 96 tiles out from the camera in each direction place their templates where they are now. A voxel is left out when it is hidden by full tiles beside it, or when all of its open faces turn away from the camera. Animated shapes move their voxels with them, so a turning part carries its voxels rather than shimmering.
3. **Each listed voxel is a cube.** Each cube is exactly the size of its voxel, with only the faces turned to the camera drawn. Cubes are drawn every frame at the window's resolution, with depth testing. Each cube reads its light from the light store described below.
4. **The cache covers the rest.** Water and glass, cut-outs, blended joints, actors, and tiles that are fading are not listed. The camera's rays still find them, and they are drawn from a short-lived voxel cache of the rays' hits, as before. Voxels wider than a tile are drawn from that cache and from the far world.

Voxel size is set for the whole scene and can be overridden per model. When the voxel look is off, the engine skips these steps.

</webui-page-segment>

## Lighting the same shapes

<webui-page-segment elevation="10">

The lighting passes trace rays against the same shapes, using the same intersection code. One set of shape definitions serves drawing, lighting, and picking.

- **Sun.** Shadow rays head toward the sun. Each one spreads a little with distance, which softens the shadow edges.
- **Point lights.** Emissive nodes that are bright enough become point lights. Every light is added, and the brightest casts a shadow.
- **Indirect light.** The engine uses two cascades of irradiance probe grids that follow the camera, in the style of DDGI. Each probe traces 64 rays in fixed directions, spread evenly over the sphere, and blends its results over several frames. Each probe also keeps a visibility term, so light does not leak through walls.
- **Light kept on voxels.** A listed voxel's light is no longer taken from the pixels that happened to see it. It is worked out from rays cast from the voxel itself: the sun's shadow, the brightest point light's shadow, the other lights, and the light bounced from the probes. Each voxel keeps that light in a store. Its light is worked out again every 8 frames, or every 32 frames when it is more than 24 tiles from the camera, and the shadow rays are cast every 16 frames. Each change eases in over a fraction of a second, so the light settles and then holds still.
- **Reflections.** Smooth surfaces get mirror-like reflection rays, which reach 48 world units before they fall to the sky. A reflection that hits a voxel already in the light store takes that voxel's light, relit for the face it hit, so it casts no shadow rays of its own. Water and glass show the stored light of what is behind them in the same way. Rough surfaces use the probes and the sky instead.

The earlier light was averaged from the pixels that happened to see each voxel, so it could depend on the view. A voxel's light now depends on where it sits in the world, so turning the camera does not change how lit something is.

</webui-page-segment>

## Trade-offs

<webui-page-segment elevation="10">

This approach fits a game built from simple, stylized shapes. It would be the wrong choice for detailed, organic models, where meshes are the better tool. The engine still has a vertex layout for polygon meshes, but nothing draws with it today.

What it gives Fabric:

- **No meshes to build or store.** A model is a short list of numbers, which keeps models small and easy to edit, version, and animate.
- **Exact shapes for the camera.** There is no level of detail to manage for the shapes the rays solve, because there are no triangles to simplify. Baked simpler versions are used only for distant tile and moving models.
- **Voxels that come from the shapes.** A visible voxel is listed whether a ray happened to hit it or not, which removed most of the holes the old cache left in distant ground. Some dark dots remain, and I have not yet chased all of them down.
- **One source of truth.** Rendering, lighting, and editor picking all use the same shape definitions.

What it costs, and what is not finished:

- **Some things are still on the old path.** Water and glass, cut-outs such as tree leaves, blended joints, actors, and fading tiles are still drawn from the voxel cache.
- **The traced passes are a fixed cost.** The camera's rays, the probes, and the shading cost about the same whatever the window size, and they are now the largest fixed part of a frame.
- **Light takes a moment to settle.** After a change, such as a door opening or grass being cut, the new light arrives over a fraction of a second, and far off it can take a little longer.
- **Distance has a limit.** The voxel list stops at 96 tiles and at voxels a tile wide. Beyond that, the cache and the far world draw the picture.
- **Speed is not yet at the goal.** The goal is 4K, or 8K with supersampling, at 60 frames a second or more. In my last measurement, on 2026-12-06, the demo's flower meadow ran at about 80 frames a second at 2560 by 1440 with supersampling on. The 4K and 8K goals are not yet measured.

</webui-page-segment>

## Keeping shaders safe

<webui-page-segment elevation="10">

With most of the engine's work in WGSL shaders, a shader error is as serious as a Rust error. The engine's shader passes are parsed and validated with naga as part of `cargo test`, so a broken shader fails the test instead of crashing the game.

You can see an early look at the engine in the [first development video](https://www.youtube.com/watch?v=Gn99fCoEPdM), and follow along on [Wyrdloom Studios' YouTube channel](https://www.youtube.com/@wyrdloom).

</webui-page-segment>

</webui-pinned-side>
