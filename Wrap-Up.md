# 1. Introduction

Modern AAA-level games showcase a vast open world filled with exciting gaming experiences. In order to provide these experiences, the world should be as immersive as possible and should contain as many rich contents as possible. From a graphics programmer's perspective, one way to provide such features is to render the world as realistically as possible. Realistic rendering would normally refer to physically-based rendering nowadays, but one of the most important aspects of realistic rendering is to **render multiple light sources in a scene**. Real-world contains various light sources from light bulbs, neon signs, mobile phones, and street lights to keyboard backlights.

In this project, I focus on the subject "Rendering Many Lights". I will be experimenting with the following pipelines:

* Forward
* Forward+
* Forward Clustered
* Deferred
* Deferred Tiled
* Deferred Clustered

There will be additional optimizations such as thin g-buffers, 2.5D culling, and AABB-based culling.

By comparing the results of these algorithms, I will analyze the implementations and conclude based on the data.

# 2. Past Works

## 2.1. Forward Rendering

Basic forward rendering algorithm:<sup>[Lauritzen10](#Lauritzen10)</sup>

```
Forward Shading:
1. For each pixel:
2.   For each light:
3.     evaluate lighting and accumulate
```

As the name implies, the forward rendering pipeline performs shading in a straightforward manner. Per pixel, per light, shade. Object rendering pass does everything<sup>[KimBarrero11](#KimBarrero11)</sup>, and this single passes over geometry to generate the "final" image<sup>[Pesce14](#Pesce14)</sup>.

Advantages:

1. Transparency via alpha blending is easy<sup>[OlssonBilleterAssarsson13](#OlssonBilleterAssarsson13)</sup>
2. MSAA and related techniques are provided by hardware features<sup>[OlssonBilleterAssarsson13](#OlssonBilleterAssarsson13)</sup>
3. Fastest in its baseline case (single light per pixel, "simple" shaders, or even baked lighting)<sup>[Pesce14](#Pesce14)</sup>

Disadvantages:

1. Light culling is inefficient<sup>[Lauritzen10](#Lauritzen10)</sup>
2. Memory footprint of all inputs because everything must be resident at the same time<sup>[Lauritzen10](#Lauritzen10)</sup>
3. All shading is done on geometry, thus we pay for all the eventual inefficiencies (e.g. partial quads, overdraw)<sup>[Pesce14](#Pesce14)</sup>

### 2.1.1. Z Pre-Pass

Improved classic forward rendering algorithm:<sup>[StewartThomas13](#StewartThomas13)</sup>

```
Z Pre-Pass

Forward Shading:
1. For each pixel:
2.   For each light:
3.     evaluate lighting and accumulate
```

By performing a depth pre-pass, also known as a "Z Pre-Pass", forward rendering can skip geometries that don't contribute to the final image. By performing a pre-depth test, we acquire the depth buffer of the scene. The depth test could be performed on whether the mesh is opaque or translucent. Normally, Z Pre-Pass is performed on opaque geometries, and based on the generated depth buffer, the forward shading pass can skip fragments that are occluded by the depth buffer.

## 2.2. Forward+ Rendering

Basic forward+ rendering algorithm:<sup>[OlssonBilleterAssarsson13](#OlssonBilleterAssarsson13)</sup>

```
(Optional) Z Pre-Pass

(Optional) Z Min/Max Bounds Per Tile Pass
1. Assign a tile per thread group
2. Per tile:
3.   Find and store the max/min depth value of the tile into a buffer

Light Assignment Pass
1. Assign a tile per thread group
2. Per tile:
3.   Per light source:
4.     If the light source intersects with the tile then  // (Optional) Use Z bounds from the previous pass to cull lights
5.       Store the light source index in the tile

Forward Shading
1. For each pixel:
2.   Look up which lights affect the pixel
3.   Per lights in the tile:
4.     Evaluate lighting and accumulate
```

Forward+ rendering is basically adding a "Tiled Shading" method into the previous baseline Forward rendering to render more lights. Tiled shading subdivides a screen into uniformly sized tiles. You can think of this as dividing the view frustum into long subfrusta. By using various intersection methods, we will cull the lights per tile, and store the surviving light sources in a list per tile. This tile list will be read when shading the pixels.

Advantages:

1. Same memory as forward, more bandwidth thus enables MSAA<sup>[Pesce14](#Pesce14)</sup>
2. Compared to forward rendering, it handles dynamic lights will good culling<sup>[Pesce14](#Pesce14)</sup>

Disadvantages:

1. Geometry is submitted twice<sup>[StewartThomas13](#StewartThomas13)</sup>
2. View dependence<sup>[Olsson15](#Olsson15)</sup>
3. Frustum-primitive tests are either too coarse or too slow<sup>[Zhdan16](#Zhdan16)</sup>
4. Frustum primitive culling is not accurate, and creates false positives<sup>[Schulz14](#Schulz14)</sup>

### 2.2.1. 2.5D Culling

One of the key disadvantages of tiled shading is **depth continuity**. When there are multiple lights in a single tile that are scattered on the z-axis, there would be some light sources that don't really contribute to the fragments of interest. One way to cull out these lights is to subdivide a tile into 32 slices through the z-axis. Before we perform a light intersection, we create a bitmask indicating in which slice the geometries reside. By the time we perform light intersection tests, we also set the bits of the slices that intersect with the light source. If a bit from the light intersection test matches with the bit mask from the geometry, then the according light source actually does contribute to the shading. If not, cull out the light.

2.5D culling algorithm:<sup>[Harada12](#Harada12)</sup>

```
1.  Per tile
2.    Per pixel
3.      Create a frustum of the tile
4.      z &larr; depth value of the pixel
5.      ldsMinZ &larr; atomicMin(z)
6.      ldsMaxZ &larr; atomicMax(z)
7.      Sync thread groups
8.      Compute the depth planes of the frustum using ldsMinZ, ldsMaxZ
9.      ldsDepthMask &larr; atomicOr(1 << getCellIndex(z))
10.     Per light source
11.       if the light source intersects with the frustum then
12.         lightDepthMask &larr; compute mask using light extent
13.         if ldsDepthMask ∧ lightDepthMask then
14.           append light to tile list
```

### 2.2.2. Z Bounds Pre-Pass

Precomputing the z min/max values when performing tiled shading helps cull out light sources that won't affect the final image. As you can see on the 2.5D culling algorithm, z min/max values are precomputed using atomic operations.

#### 2.2.2.1. Parallel Reduction

Atomic operations are useful but not efficient. It is better to use a compute-friendly algorithm, "parallel reduction"<sup>[Thomas15](#Thomas15)</sup>.

Algorithm<sup>[Thomas15](#Thomas15)</sup>:
```
1. For each time:
2.   Take a thread id, compare it with another thread id's value (by some stride)
3.   Take the min value of them
```

![ParallelZReduction](https://user-images.githubusercontent.com/27753696/184798225-4bd8d363-b0de-4934-85fa-df55f25563dc.png)

### 2.2.3. AABB Intersection Test

Rather than frustum culling, AABB intersection test improves false positive rate issues<sup>[Thomas15](#Thomas15)</sup>.

## 2.3. Forward Clustered Rendering

Clustered shading is a higher-dimensional tiled shading such that tiled shading performs screen subdivision in 2-dimension, but clustered shading performs it in 3-dimension, including the z-axis. By subdividing the depth domain, depth pre-pass can be avoided.

Advantages:
1. Simplicity<sup>[Persson15](#Persson15)</sup>
2. Performance<sup>[Persson15](#Persson15)</sup>

## 2.4. Deferred Rendering

The goal of the deferred rendering is to solve the overdraw issue by decoupling shading from geometric complexity<sup>[Olsson15](#Olsson15)</sup>. The bottleneck of a rendering pipeline is normally the pixel shader due to the complex lighting work it has to compute. When overdraw occurs, hidden fragments consume such computing power which is ultimately unnecessary. Thus, deferred rendering splits the shading pass into two passes: the geometry pass and the lighting pass. Geometry pass simply writes the data needed for light shadings such as normals, diffuse albedos, etc. into multiple render targets or MRTs. This buffer is called the Geometry buffer, or the G-Buffer. Lighting pass reads the G-Buffer and lighting-related data such as shadow maps to perform the final shading.

Traditional deferred shading:<sup>[Andersson09](#Andersson09)</sup>

```
Geometry Pass
1. Render scene geometry into G-Buffer

Lighting Pass
1. Read G-Buffer and light sources
2. Per light
3.   Render geometries enclosing the light area
```

Advantages:
1. Predictable performance proportional to the lights' screen-space areas<sup>[Shishkovtsov05](#Shishkovtsov05)</sup>
2. Render each triangle exactly once<sup>[Hargreaves04](#Hargreaves04)</sup>
3. Shade each visible pixel exactly once<sup>[Hargreaves04](#Hargreaves04)</sup>
4. Lighting costs are independent of scene complexity<sup>[Koonce07](#Koonce07)</sup>
5. Faster lighting<sup>[KnightRitchieParrish11](#KnightRitchieParrish11)</sup>

Disadvantages:
1. Large frame-buffer size<sup>[Calver03](#Calver03)</sup>
2. Potentially high fill-rate<sup>[Calver03](#Calver03)</sup>
3. Transparency is very hard<sup>[Calver03](#Calver03)</sup>
4. Can't take advantage of hardware multisampling<sup>[Hargreaves04](#Hargreaves04)</sup>

### 2.4.1. Thin G-Buffers

Advantages:
1. Less bandwidth/memory<sup>[SousaWenzelRaine13](#SousaWenzelRaine13)</sup>

We can compress some data to minimize the memory used for G-Buffer. Data such as positions can be constructed from the depth buffer, albedos can be compressed into YCbCr format, and normals can be compressed into 24 bpp.

Normal Compression methods:
1. Z Reconstruction from View Space Normal XY
2. Spherical Coordinates
3. Spheremap Transform
4. Stereographic Projection
5. Octahedral Normal Vectors

## 2.5. Deferred Tiled Rendering

Algorithm:<sup>[OlssonAssarsson11](#OlssonAssarsson11)</sup>

```
Light Assignment
1. Construct a screen-space grid
2. (Optional) find min/max z bounds for each tile
3. Per light
4.   Find the screen space extents of the light volume and append the light ID to each affected grid
5.     Store the culling results in a texture/buffer

Geometry Pass
1. Render the (opaque) geometry into the G-Buffers

Lighting Pass
1. Per Pixel:
2.   Sample the G-Buffers at the pixel
3.   Accumulate light contributions from all lights in the tile the pixel resides
4.   Output total light contributions to the frame buffer
```

Advantages:
1. Fastest and most flexible<sup>[Lauritzen10](#Lauritzen10)</sup>
2. Low bandwidth<sup>[Olsson15](#Olsson15)</sup>

Disadvantages:
1. UAV writing might be slower than standard PS<sup>[Andersson09](#Andersson09)</sup>

## 2.6. Deferred Clustered Rendering

Algorithm<sup>[OlssonBilleterAssarssonHpg12](#OlssonBilleterAssarssonHpg12)</sup>:

```
Light Assignment
1. Cluster assignment
2. Find unique clusters
3. Assign lights to clusters

Geometry Pass

Lighting Pass
```

# 3. Implementations

## 3.1. Forward Pipelines

### 3.1.1. Baseline

![ForwardPipeline](https://user-images.githubusercontent.com/27753696/184789128-5f88f7b9-53f8-4c02-85ea-49a528b5b953.png)

### 3.1.2. Forward+

![Forward+Pipeline](https://user-images.githubusercontent.com/27753696/184789043-61433429-09a9-417d-9ade-21e8660fa014.png)

### 3.1.3. Forward+ 2.5D Culling, AABB-based Culling

![Forward+2_5dAabbPipeline](https://user-images.githubusercontent.com/27753696/184789097-b952ecc3-2ecb-4a51-a8bd-90964f86d2e9.png)

### 3.1.4. Forward Clustered

![ForwardClusteredPipeline](https://user-images.githubusercontent.com/27753696/184788929-e1a9b804-cc81-4d6f-814c-e4b60f9ba349.png)

## 3.2. Deferred Pipelines

### 3.2.1. Baseline

![DeferredPipeline](https://user-images.githubusercontent.com/27753696/184788715-425bdb3c-1e0f-429a-b3f8-c7ffd8e089c1.png)

### 3.2.2. Deferred Tiled 

![DeferredTiledPipeline](https://user-images.githubusercontent.com/27753696/184788615-91f2f954-df83-4557-9339-4f9637c231a6.png)

### 3.2.3. Deferred Tiled 2.5D Culling, AABB-based Culling

![DeferredTiled2_5dAabbPipeline](https://user-images.githubusercontent.com/27753696/184788659-fbd73488-3140-4b56-931d-32dc2b0a1727.png)

### 3.2.4. Deferred Clustered

![DeferredClusteredPipeline](https://user-images.githubusercontent.com/27753696/184788886-58238fd2-b4e4-4396-846c-4c8bd10961cd.png)

# 4. Analysis

## 4.1. Profiling

### 4.1.1. Opaque

![OpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/184781866-ac30a44d-a0c8-47b6-bd17-716f76d52a85.png)

|Pipeline                          |Average Duration (ms)|
|----------------------------------|---------------------|
|Forward Clustered                 |1.320684             |
|Forward+ 2.5D AABB                |1.027591             |
|Thin G-Buffer Clustered           |1.271350             |
|**Thin G-Buffer Tiled 2.5D AABB** |**0.937515**         |
|Thin G-Buffer DICE Tiled 2.5D AABB|1.220289             |

### 4.1.2. Light Assignment

![LightAssignmentOptimizedDuration](https://user-images.githubusercontent.com/27753696/184782185-48412414-3140-40fe-b6ef-96af44c0fd62.png)

|Pipeline                     |Average Duration (ms)|
|-----------------------------|---------------------|
|Forward Clustered            |0.079354             |
|Forward+ 2.5D AABB           |0.068422             |
|Thin G-Buffer Clustered      |0.079354             |
|Thin G-Buffer Tiled 2.5D AABB|0.068321             |

### 4.1.3. Geometry Pass

GBuffer Layout:

* Killzone-based GBuffer:

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.G G11F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.B B10F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Normal.X R16F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Normal.Y G16F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Normal.Z B16F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">A16F</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">World Pos.X or Specular Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">World Pos.Y or Specular Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">World Pos.Z or Specular Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Specular Mask A8U</td>
</tr>
<tr>
<td>RT 3</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8U</td>
</tr>
</tbody>
</table>

Total **160 bits**, 20 bytes. 41,472,000 bytes(41.472 MB) needed per back buffer in swap chain for a single FHD resolution(1920 &times; 1080) buffer.

* Thin GBuffer:

<table>
<thead>
<tr>
<td>MRTs</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">R</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">G</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:black">A</td>
</tr>
</thead>
<tbody>
<tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11F</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.G G11F</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.B B10F</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Octahedral Encoded Normal.X R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Octahedral Encoded Normal.Y G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Octahedral Encoded Normal.Z B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8U</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8U</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8U</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8U</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Specular Mask A8U</td>
</tr>
</tbody>
</table>

Total **96 bits**, 12 bytes. 24,883,200 bytes(24.8832 MB) needed per back buffer in swap chain for a single FHD resolution(1920 &times; 1080) buffer.

![GeometryPhaseThinVsFatDurations](https://user-images.githubusercontent.com/27753696/184783847-a4daa358-9768-4775-aed7-2e6c89cad964.png)

|Pipeline                         |Average Duration (ms)|
|---------------------------------|---------------------|
|Killzone G-Buffer Tiled 2.5D AABB|0.148213             |
|Thin G-Buffer Tiled 2.5D AABB    |0.135288             |

### 4.1.4. Lighting Pass

![LightingPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/184784373-86eb3e98-0960-4080-a2f5-7944bd1000b4.png)

|Pipeline                          |Average Duration (ms)|
|----------------------------------|---------------------|
|Killzone G-Buffer Tiled 2.5D AABB |0.821894             |
|Thin G-Buffer Tiled 2.5D AABB     |0.802206             |
|Thin G-Buffer Tiled DICE 2.5D AABB|1.084885             |
|Thin G-Buffer Clustered           |1.135321             |

## 4.2. Comparisons

### 4.2.1. Fastest in its baseline case (single light per pixel, "simple" shaders, or even baked lighting)<sup>[Pesce14](#Pesce14)</sup>

![DefaultDurations](https://user-images.githubusercontent.com/27753696/184052344-b49eb532-4224-422c-9cc3-dcb927828809.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Forward             |9.076647             |
|Deferred            |8.546436             |
|Thin G-Buffer       |8.467719             |

**Thin G-Buffer Deferred Rendering's baseline case is the fastest**


### 4.2.2. Memory footprint of all inputs

* Forward Rendering
  * Least memory necessary (least bandwidth, at least in theory).<sup>[Pesce14](#Pesce14)</sup>
  * Low storage overhead<sup>[Olsson15](#Olsson15)</sup>
  * Everything must be resident at the same time!<sup>[Lauritzen10](#Lauritzen10)</sup>

|Pipelines             |Additional Memory|
|----------------------|-----------------|
|Forward               |0                |
|Forward+              |69,568 (depth bounds) + 22,272 (light buffer) + 100,051,200 (light grid) = 100,143,040|
|Forward Clustered     |4,177,920 (light cluster AABB) + 22,272 (light buffer) + 3,201,638,400 (light cluster) = 3,205,838,592|
|Thin GBuffer          |24,883,200 (G-Buffers)|
|Thin GBuffer Tiled    |69,568 (depth bounds) + 22,272 (light buffer) + 100,051,200 (light grid) + 24,883,200 (G-Buffers) = 125,026,240|
|Thin GBuffer Clustered|4,177,920 (light cluster AABB) + 22,272 (light buffer) + 3,201,638,400 (light cluster) + 24,883,200 (G-Buffers) = 3,230,721,792|

**Forward rendering indeed requires the least memory, while thin G-buffer requires the most memory.**

|Pipelines             |Additional Memory|Total Memory Footprint (excluding textures, SSAO, shadow map)|
|----------------------|-----------------|-------------------------------------------------------------|
|Forward               |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) = 113,400,984 (x29)|3,288,628,536|
|Forward+              |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 100,051,200 (Light Grid) = 213,452,184 (x29)|5,821,366,272|
|Forward Clustered     |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 3,201,638,400 (Light Cluster) = 3,315,039,384 (x29)|96,136,142,136|
|Thin GBuffer          |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 136,074,880 (Lighting x1)|136,074,880|
|Thin GBuffer Tiled    |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 100,051,200 (Light Grid) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 236,126,535 (Lighting x1)|236,126,080|
|Thin GBuffer Tiled DICE|2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 136,074,880 (Lighting x1)|136,074,880|
|Thin GBuffer Clustered|2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 3,201,638,400 (Light Cluster) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 3,337,713,280 (Lighting x1)|3,337,713,280|

**Thin G-Buffer Tiled DICE compute-based rendering requires the least memory footprint whereas Forward clustered rendering requires the most memory footprint.**

### 4.2.3. Performance Scalability by Screen Resolution

* Deferred Rendering
  * Lighting cost is independent of scene complexity.<sup>[Koonce07](#Koonce07)</sup>
  * When using deferred buffers, adding more layers of effects generally results in a linear, fixed cost per frame for additional full-screen post-processing passes regardless of the number of models on screen, whereas the same effect with forward rendering exhibits an exponential cost behavior.<sup>[FilionMcNaughton08](#FilionMcNaughton08)</sup>
  * Less draw calls, fewer shader permutations, one or few lighting shaders that can be hand-optimized well.<sup>[Pesce14](#Pesce14)</sup>

![Forward+2_5dAabbLightAssignmentDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330973-b18dac8a-7438-4768-b80f-d2e7641b33a2.png)

![ForwardClusteredOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330995-ba4bed1f-9c11-46e7-92be-e3f80ecfaf41.png)

![ForwardClusteredLightAssignmentDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330993-59ed0d18-ff0b-4b01-b990-1eca9f763d57.png)

![ThinGBufferT‎iled2_5dAabbOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331069-2b4a8902-3379-45e1-84aa-e15dbf758046.png)

![ThinGBufferT‎iled2_5dAabbGeometryPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331074-af7c6039-01f4-4929-8315-55acc5410209.png)

![ThinGBufferT‎iled2_5dAabbLightingPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331078-10ca13eb-776e-4301-94b8-3c31ab2dd9e3.png)

### 4.2.4. Bandwidth Analysis

* Deferred Rendering
  * Large frame-buffer size<sup>[Calver03](#Calver03)</sup>
  * Potentially high fill-rate<sup>[Calver03](#Calver03)</sup>
  * Framebuffer bandwidth can easily get out of hand<sup>[Hargreaves04](#Hargreaves04)</sup>
  * It still needs a lot of memory to store the geometric buffer, it produces a noticeable impact on fill rate<sup>[Placeres06](#Placeres06)</sup>
  * Memory bandwidth (reading four render targets for each light)<sup>[EngelSiggraph09](#EngelSiggraph09)</sup>
  * Higher memory and bandwidth requirements<sup>[Kaplanyan10](#Kaplanyan10)</sup>
  * Reading lighting inputs from G-buffer &larr; overhead<sup>[Lauritzen10](#Lauritzen10)</sup>
  * Requires more memory<sup>[Thibieroz11](#Thibieroz11)</sup>
  * The cost of increased memory requirements (the Gbuffer is much larger than a color buffer) and much higher memory bandwidth usage.<sup>[OlssonBilleterAssarsson13](#OlssonBilleterAssarsson13)</sup>
  * G-Buffer bandwidth consumption<sup>[StewartThomas13](#StewartThomas13)</sup>
  * Uses more memory and bandwidth. Might be slower due to more memory communication needed, especially in areas with simple lighting.<sup>[Pesce14](#Pesce14)</sup>
  * Large frame buffer<sup>[Olsson15](#Olsson15)</sup>
  * High memory bandwidth usage<sup>[Olsson15](#Olsson15)</sup>
  * Lighting is likely to become bandwidth limited<sup>[Zhdan16](#Zhdan16)</sup>
  * Very high bandwidth on desktop due to fill-rate/bandwidth<sup>[Arntzen20](#Arntzen20)</sup>

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Opaque Render</th>
        </tr>
        <tr>
            <th colspan="3">DRAM Read/Write Utilization</th>
            <th>DRAM Activity</th>
            <th>L1 Cache</th>
            <th>L2 Cache</th>
        </tr>
        <tr>
            <th>Percentage utilization of DRAM reads</th>
            <th>Percentage utilization of DRAM writes</th>
            <th>Total DRAM Read/Write Utilization</th>
            <th>Percentage of memory cycles that a read or write request to DRAM was active</th>
            <th>Read/write utilization</th>
            <th>Read/write utilization</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Forward</td>
            <td>0.333333</td>
            <td>0</td>
            <td>0.333333</td>
            <td>1</td>
            <td>94.333333</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Forward+</td>
            <td>1</td>
            <td>0</td>
            <td>1</td>
            <td>2</td>
            <td>94</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>1</td>
            <td>0.333333</td>
            <td>1.333333</td>
            <td>2</td>
            <td>93</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>3</td>
            <td>2</td>
            <td>5</td>
            <td>5</td>
            <td>89.666667</td>
            <td>7</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>2</td>
            <td>1</td>
            <td>3</td>
            <td>4</td>
            <td>91</td>
            <td>6</td>
        </tr>
        <tr>
            <td>Deferred Default</td>
            <td>1</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>89.333333</td>
            <td>4.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>3</td>
            <td>1</td>
            <td>4</td>
            <td>4.333333</td>
            <td>87</td>
            <td>6</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>3</td>
            <td>1</td>
            <td>4</td>
            <td>4.666667</td>
            <td>86.333333</td>
            <td>6</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>6</td>
            <td>3.33333</td>
            <td>9.33333</td>
            <td>10</td>
            <td>78</td>
            <td>10.333333</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>5</td>
            <td>3</td>
            <td>8</td>
            <td>8</td>
            <td>85.333333</td>
            <td>9</td>
        </tr>
        <tr>
            <td>Thin G-Buffer Default</td>
            <td>1</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>90</td>
            <td>4.333333</td>
        </tr>
        <tr>
            <td>Thin G-Buffer Tiled</td>
            <td>2.666667</td>
            <td>1</td>
            <td>3.666667</td>
            <td>4</td>
            <td>87</td>
            <td>5.333333</td>
        </tr>
        <tr>
            <td>Thin G-Buffer Tiled 2.5D Culling</td>
            <td>3</td>
            <td>1</td>
            <td>4</td>
            <td>4.666667</td>
            <td>86.333333</td>
            <td>6</td>
        </tr>
        <tr>
            <td>Thin G-Buffer Tiled 2.5D, AABB-based Culling</td>
            <td>6</td>
            <td>3.33333</td>
            <td>9.33333</td>
            <td>10</td>
            <td>78</td>
            <td>10.333333</td>
        </tr>
        <tr>
            <td>Thin G-Buffer Clustered</td>
            <td>5</td>
            <td>3</td>
            <td>8</td>
            <td>8</td>
            <td>85.333333</td>
            <td>9</td>
        </tr>
    </tbody>
</table>

### 4.2.5. Frustum-primitive light culling

* Tiled Shading
  * Frustum-primitive tests are either too coarse or too slow<sup>[Zhdan16](#Zhdan16)</sup>

![ThinGBufferFrustumVsAABBOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184520126-5fcb56af-584b-4465-8fd3-ac19d4f44259.png)

* Tiled Shading
  * Frustum primitive culling is not accurate and creates false positives<sup>[Schulz14](#Schulz14)</sup>

* Density Tiled vs Tiled 2.5D AABB vs Clustered

![ThinGBufferTiledLightDensity](https://user-images.githubusercontent.com/27753696/184522370-faceb111-534e-4f0f-82e8-5c1eaafc0ba5.png)

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184522367-57985816-719a-46f9-a6e3-a4ee6e863c64.png)

![ThinGBufferClusteredLightDensity](https://user-images.githubusercontent.com/27753696/184522374-485ef1a5-0231-4479-a70e-36e205d0d912.png)

* False Positive Rate Tiled vs Tiled 2.5D AABB vs Clustered

![ThinGBufferTiledFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522387-04f6b10f-e92a-4543-91c4-2a0391b77ab5.png)

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522362-47661c5c-1d01-44aa-8e0e-b32d5d5e17bf.png)

![ThinGBufferClusteredFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522373-d44c6523-3034-4715-8904-bd1d31b24a45.png)

### 4.2.6. UAV writing might be slower than standard PS<sup>[Andersson09](#Andersson09)</sup>

![ThinGBufferCSvsPSOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184520092-6c1c7dbe-7184-4048-8c37-b6c6321f450e.png)

### 4.2.7. Culling overhead for small light sources<sup>[Andersson09](#Andersson09)</sup>

![ThinGBufferTiledLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585461-1c5791d7-7cd8-4a83-a2c0-97186efc2280.png)

![ThinGBufferTiledDiceLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585473-65ac2ba5-c246-4868-80af-9a2717fae641.png)

![ClusteredLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585445-7a71af92-c40e-40d5-afe2-01589469c923.png)

### 4.2.8. Performance<sup>[Persson15](#Persson15)</sup>

![ThinGBufferClusteredVsTiledOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184522227-a0f51085-721e-41d7-af3b-881b104eec2e.png)

# 5. Optimizations

## 5.1. Analysis

![LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184626204-6e61d420-668d-4ba6-b26f-dc5b75a66f63.png)

**Problem 1: Clustered light assignment takes too much time**

![ThinGBufferOpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/184626314-0aced44f-043a-48a3-836f-7c29646fb11b.png)

**Problem 2: Clustered shading takes too much time**

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184626362-ad905be9-b2c2-482b-9eaf-b9f7708b4d6a.png)
Tiled 2.5D AABB Light Density

![ThinGBufferClusteredLightDensity](https://user-images.githubusercontent.com/27753696/184626392-18d3d546-1af1-4e6a-9464-099af167de6b.png)
Clustered Light Density

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184626349-85c7bc24-b2c6-4cbb-b218-b8f9ef6b0086.png)
Tiled 2.5D AABB False Positive Rate

![ThinGBufferClusteredFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184626381-c39820d8-31c8-4921-8e19-bc5e7eac1e3b.png)
Clustered False Positive Rate

**Problem 3: Worse false positive rate than tiled????**

![ClusteredLightAssignmentCullingDurationAnalysispng](https://user-images.githubusercontent.com/27753696/184630347-94f8e8b8-c2ef-4f10-b2d3-4fdbc0646764.png)

**Problem 4: Light Assignment is the bottleneck**

## 5.2. Solutions

### 5.2.1. Heuristic Light Cluster Size

* Light Assignment / Culling Comparison

![HeuristicClusterSizeLightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184628514-1f599a0c-9d36-4c4e-b484-9083e9d9ff4e.png)

|Pipeline              |Duration|
|----------------------|--------|
|Tiled 2.5D AABB       |0.209762|
|Clustered             |2.720849|
|Heuristic Cluster Size|2.720396|

* Opaque Render

![HeuristicClusterSizeOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184628635-6748fc24-ed6f-447e-b12d-e3f8da8782ec.png)

|Pipeline              |Duration|
|----------------------|--------|
|Tiled 2.5D AABB       |3.374451|
|Clustered             |5.160201|
|Heuristic Cluster Size|5.165123|

Conclusion: **Improves performance by a small amount**. However, this isn't the main bottleneck of the pipeline.

### 5.2.2. Try Different Cluster Sizes

#### 5.2.2.1. 64 x 64 x 16

![Clustered64x64x16LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184631422-d2bc23e7-3632-449a-8efd-aa218637465c.png)

![Clustered64x64x16OpaqueDuration](https://user-images.githubusercontent.com/27753696/184631428-63140f25-00f2-4880-9aea-b992f2c098af.png)

#### 5.2.2.2. 64 x 64 x 32

![Clustered64x64x32LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184631763-74441dcb-90e2-4b0d-9038-aa8232e11cb2.png)

![Clustered64x64x32OpaqueDuration](https://user-images.githubusercontent.com/27753696/184631772-5645db0a-2bf8-4c3e-8e4e-8f0a9e9baad4.png)

* Light Density Tiled 2.5D AABB vs Clustered

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184632653-3437a3de-875e-47da-8be6-f8d5e85d4f38.gif)

![Cluster64x64x32LightDensity](https://user-images.githubusercontent.com/27753696/184632623-5419afc8-8276-4950-905f-f92be1d96d51.gif)

* False Positive Rate Tiled 2.5D AABB vs Clustered

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184632683-2e89b7fd-044a-4485-b356-d3bdad273d43.gif)

![Cluster64x64x32FalsePositiveRate](https://user-images.githubusercontent.com/27753696/184632631-7fe8f373-74ec-45b2-8bb7-edb6f70b97ea.gif)

### 5.2.3. Different AABB Assignment

The previous method transforms clip space min/max points into view space points, then draw a line to the near/far plane of the view frustum to compute the view space min/max points. These points are used to create the view space AABBs, then transformed into world space AABBs. This method however resulted in poor light culling, resulting in larger false positive rates.

The new method I used was to instead transform the near/far plane z values into screen space to create the screen space min/max points, then transform the points into world space coordinate to create the world space AABB. This resulted in tighter light culling.

# 6. Conclusions

## 6.1. Performance

Based on my implementations, the Tiled shading with 2.5D culling and AABB-based light culling optimization demonstrated the best performance.

However, based on other people's research, clustered shading normally performs better than tiled shading. The reason my implementation of clustered shading performs poorly than the optimized tiled shading is due to the false positive rate. The AABB culling of the clustered shading fails to cull out certain lights giving zero contribution to the final pixel.

## 6.2. Implementation

Personally, implementing tiled shading was easier than implementing clustered shading. This is due to the space transformation issues, and floating point precision issues the clustered shading has. The easiest pipeline to implement was the compute-based tiled rendering from DICE and INTEL due to the fact that it directly uses the thread local light list for shading. However, because the shading is performed in CS, not PS, the performance is slightly slower than the PS-based version.

## 6.3. Limitations

The current test scene is a Sponza scene with a few (196) shadowed cone lights. In order to better test and optimize the pipeline, larger scenes with sparser, more, various light sources are needed. However, in order to focus on the rendering pipeline, I haven't spent additional time budget on implementing 3D scene import system.

## 6.4. Further Optimizations

We have concluded that the reason clustered shading failed to outperform tiled shading is due to the light assignment bottleneck. In order to cull out unnecessary light sources, a few other optimization techniques have been introduced. One of the most famous ones is the "Conservative Rasterization of Lights" for near-perfect light culling. By amortizing the power of the graphics pipeline, we can conservatively rasterize the simple light meshes into a low-res frame buffer which acts as the tiled / clustered light list.

Another optimization would be minimizing the memory burden clustered shading implies by using z-binning. Basically, sort the lights in the view frustum by depth, and store the min/max index of the lights per predefined depth slice indices.

The most recent article on optimizing tiled/clustered shading was "Improved Culling for Tiled and Clustered Rendering"<sup>[Drobot17](#Drobot17)</sup> presented in SIGGRAPH Advances in Real-Time Rendering in Games course in 2017. Due to my lack of knowledge regarding GPU optimizations and lack of time, I haven't thoroughly understood the entire course, however, the course itself provides rich information on tiled/clustered optimizations.

# References

<a id="Andersson09" href="https://www.ea.com/frostbite/news/parallel-graphics-in-frostbite-current-future">Parallel Graphics in Frostbite - Current Future</a>. [Johan Andersson](https://www.linkedin.com/in/repii/), [DICE](https://www.dice.se/) / [Embark Studios](https://www.embark-studios.com/). 
SIGGRAPH 2009: Beyond Programmable Shading Course.<br>
<a id="Calver03" href="https://www.beyond3d.com/content/articles/19/1">Photo-realistic Deferred Lighting</a>. [Dean Calver](https://www.linkedin.com/in/deanoc/), [Climax](https://www.climaxstudios.com/) / [Snapshot Games](https://www.snapshotgames.com/). [Beyond3D](https://www.beyond3d.com/).<br>
<a id="Drobot17" href="http://advances.realtimerendering.com/s2017/#_TESSELLATION_IN_CALL">Improved Culling for Tiled and Clustered Rendering</a>. [Michal Drobot](https://www.linkedin.com/in/michal-drobot/), [Infinity Ward](https://www.infinityward.com/). [SIGGRAPH 2017: Advances in Real-Time Rendering in Games Course](http://advances.realtimerendering.com/s2017/).<br>
<a id="Harada12" href="https://e8040b55-a-62cb3a1a-s-sites.googlegroups.com/site/takahiroharada/storage/2012SA_2.5DCulling.pdf?attachauth=ANoY7crz6LiGa4Pg6UUy3BMrqNfxng8akXQbQQmX6zfKc8so5lMDSGuVO7d6jpoWN5pr1vFTndtY8qGT_4VgMc5_ikexCrof0i9-4cYxoUCrbtswcuGC2w_0ymMqZ3x-WVQ-4XRkD1hMLi1KO3tNpXSf-TnE-o4R1rxKxAFzeK5RS6kXj5yAje2yHKcNQf8ugsHc0ZVZYyyqWNM9WY9rBjcnx37CgAArVwe1pHr9cDHeHe4rFWYXz_w%3D&attredirects=0">A 2.5D Culling for Forward+</a>. [Takahiro Harada](https://sites.google.com/site/takahiroharada/), [AMD](https://www.amd.com/en). [SIGGRAPH ASIA 2012](https://www.siggraph.org/asia2012/).<be>
<a id="Hargreaves04" href="https://my.eng.utah.edu/~cs5600/slides/Wk%209%20D3DTutorial_DeferredShading.pdf">Deferred Shading</a>. [Shawn Hargreaves](https://shawnhargreaves.com/), [Climax](https://www.climaxstudios.com/) / [Microsoft](https://www.microsoft.com/ko-kr/). [GDC 2004](https://www.gdcvault.com/free/gdc-04/)<br>
<a id="KimBarrero11" href="https://blog.popekim.com/en/2011/11/15/slides-rendering-tech-of-space-marine.html">Rendering Tech of Space Marine</a>. [Pope Kim](https://blog.popekim.com/en/), [Relic Entertainment](https://www.relic.com/) / [POCU](https://pocu.academy/ko). [Daniel Barrero](https://www.linkedin.com/in/danielbarrero/), [Relic Entertainment](https://www.relic.com/). [KGC 2011](https://www.khronos.org/events/korea-games-conference-2011).<be>
<a id="KnightRitchieParrish11" href="https://gameenginegems.com/gemsdb/article.php?id=32">Screen-Space Classification for Efficient Deferred Shading</a>. [Balor Knight](https://twitter.com/kernigit), [Black Rock Studio](https://en.wikipedia.org/wiki/Black_Rock_Studio). Matthew Ritchie, [Black Rock Studio](https://en.wikipedia.org/wiki/Black_Rock_Studio). [George Parrish](https://sites.google.com/view/georgeparrish/), [Black Rock Studio](https://en.wikipedia.org/wiki/Black_Rock_Studio). [Game Engine Gems 2](https://gameenginegems.com/gemsdb/book.php?id=2).<br>
<a id="Koonce07" href="https://developer.nvidia.com/gpugems/gpugems3/part-iii-rendering/chapter-19-deferred-shading-tabula-rasa">Deferred Shading in Tabula Rasa</a>. [Rusty Koonce](https://www.linkedin.com/in/rusty-koonce-9654819/), [NCSoft Corporation](https://kr.ncsoft.com/en/index.do) / [Facebook](https://about.facebook.com/). [GPU Gems 3](https://developer.nvidia.com/gpugems/gpugems3/foreword).<br>
<a id="Lauritzen10" href="https://www.intel.com/content/www/us/en/developer/articles/technical/deferred-rendering-for-current-and-future-rendering-pipelines.html">Deferred Rendering for Current and Future Rendering Pipelines</a>. [Andrew Lauritzen](https://dl.acm.org/profile/81310499387), [Intel Corporation](https://www.intel.com/content/www/us/en/homepage.html). SIGGRAPH 2010: Beyond Programmable Shader Course.<br>
<a id="Persson15" href="https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fefficientshading.com%2Fwp-content%2Fuploads%2Fs2015_practical.pptx&wdOrigin=BROWSELINK">Practical Clustered Shading</a>. [Emil Persson](http://www.humus.name/), [Avalanche Studios](https://avalanchestudios.com/) / [Elemental Games](https://elemental.games/). [SIGGRAPH 2015: Real-Time Many-Light Management and Shadows with Clustered Shading Course](http://s2015.siggraph.org/attendees/courses/sessions/real-time-many-light-management-and-shadows-clustered-shading.html).<br>
<a id="Pesce14" href="http://c0de517e.blogspot.com/2014/09/notes-on-real-time-renderers.html">Notes on Real-Time Renderers</a>. [Angelo Pesce](http://c0de517e.blogspot.com/), [Activision](https://www.activision.com/) / [Roblox](https://www.roblox.com/). [C0DE517E Blog](http://c0de517e.blogspot.com/).<br>
<a id="Olsson15" href="https://efficientshading.com/wp-content/uploads/s2015_introduction.pdf">Introduction to Real-Time Shading with Many Lights</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [SIGGRAPH 2015: Real-Time Many-Light Management and Shadows with Clustered Shading Course](http://s2015.siggraph.org/attendees/courses/sessions/real-time-many-light-management-and-shadows-clustered-shading.html).<br>
<a id="OlssonAssarsson11" href="https://efficientshading.com/2011/01/01/tiled-shading/">Tiled Shading</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx)  / [Epic Games](https://www.epicgames.com/site/en-US/home). [Ulf Assarsson](http://www.cse.chalmers.se/~uffe/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx). [Journal of Graphics, GPU, and Game Tools](https://www.tandfonline.com/doi/abs/10.1080/2151237X.2011.632611?tab=permissions&scroll=top).<br>
<a id="OlssonBilleterAssarsson13" href="https://efficientshading.com/2013/01/01/tiled-forward-shading/">Tiled Forward Shading</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [Markus Billeter](https://www.linkedin.com/in/markus-billeter-92b89a107/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [University of Leeds](https://www.leeds.ac.uk/). [Ulf Assarsson](http://www.cse.chalmers.se/~uffe/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx). [GPU Pro 4](http://gpupro.blogspot.com/2012/11/gpu-pro-4-book-cover.html).<br>
<a id="OlssonBilleterAssarssonHpg12" href="https://efficientshading.com/2012/01/01/clustered-deferred-and-forward-shading/">Clustered Deferred and Forward Shading</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [Markus Billeter](https://www.linkedin.com/in/markus-billeter-92b89a107/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx). [Ulf Assarsson](http://www.cse.chalmers.se/~uffe/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx). [HPG 2012](https://kesen.realtimerendering.com/hpg2012-Changelog.htm).<br>
<a id="Schulz14" href="https://www.gdcvault.com/play/1020432/Moving-to-the-Next-Generation">Moving to the Next Generation—The Rendering Technology of Ryse</a>. Nicolas Schulz, [Crytek](https://www.crytek.com/). [GDC 2014](https://www.gdcvault.com/free/gdc-14).<br>
<a id="Shishkovtsov05" href="https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-9-deferred-shading-stalker">Deferred Shading in S.T.A.L.K.E.R.</a>. [Oleksandr Shyshkovtsov](https://www.linkedin.com/in/olesshishkovtsov/), [GSC Game World](https://www.gsc-game.com/) / [4A Games](https://www.4a-games.com.mt/). [GPU Gems 2](https://developer.nvidia.com/gpugems/gpugems2/inside-front-cover).<br>
<a id="SousaWenzelRaine13" href="https://www.crytek-hq.com/crytek/crytek-news/1509-the-rendering-technologies-of-crysis-3">The Rendering Technologies of Crysis 3</a>. [Tiago Sousa](https://www.linkedin.com/in/tsousa/), [Crytek](https://www.crytek.com/) / [id Software](https://www.idsoftware.com/). [Carsten Wenzel](https://www.linkedin.com/in/cwenzel/), [Crytek](https://www.crytek.com/) / [Cloud Imperium Games](https://cloudimperiumgames.com/). [Chris Raine](https://www.linkedin.com/in/christopher-raine-46a9654/), [Crytek](https://www.crytek.com/). [GDC 2013](https://www.gdcvault.com/free/gdc-13/).<br>
<a id="StewartThomas13" href="https://www.gdcvault.com/play/1017627/Advanced-Visual-Effects-with-DirectX">Tiled Rendering Showdown: Forward++ vs. Deferred Rendering</a>. [Jason Stewart](https://www.linkedin.com/in/jasonestewart/), [AMD](https://www.amd.com/en). [Gareth Thomas](https://www.linkedin.com/in/gareth-thomas-032654b/), [AMD](https://www.amd.com/en). [GDC 2013](https://www.gdcvault.com/free/gdc-13/).<br>
<a id="Thomas15" href="https://www.gdcvault.com/browse/gdc-15/play/1021763">Advancements in Tiled-Based Compute Rendering</a>. [Gareth Thomas](https://www.linkedin.com/in/gareth-thomas-032654b/), [AMD](https://www.amd.com/en). [GDC 2015](https://www.gdcvault.com/free/gdc-15/).<br>
<a id="Zhdan16" href="https://www.gdcvault.com/play/1023510/Advanced-Graphics-Techniques-Tutorial-Day">Tiled Shading: Light Culling—Reaching the Speed of Light</a>. [Dmitry Zhdan](https://dl.acm.org/profile/99659432320), [NVIDIA](https://www.nvidia.com/en-us/). [GDC 2016](https://www.gdcvault.com/free/gdc-16/).<br>