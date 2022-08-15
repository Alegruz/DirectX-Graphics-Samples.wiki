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

# 3. Analysis

## Profiling

### Deferred Pipelines

* All Deferred Pipelines (without the first few frames for the scene render graph)

![DeferredSceneRenderDurations](https://user-images.githubusercontent.com/27753696/183858161-a35a690e-ca15-4b40-b56f-f36a452a3abc.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |9.594849             |
|Tiled               |4.416379             |
|Tiled 2.5D          |4.430957             |
|Tiled 2.5D AABB     |2.029654             |
|Tiled DICE          |2.712821             |
|Tiled DICE 2.5D     |2.715503             |
|**Tiled DICE 2.5D AABB**|**2.004537**             |
|Tiled INTEL         |2.700814             |
|Clustered           |3.026203             |

![DeferredOpaqueDurations](https://user-images.githubusercontent.com/27753696/183859865-196181f9-ff08-4516-8e8d-4db8e60d58e9.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |8.546436             |
|Tiled               |3.338022             |
|Tiled 2.5D          |3.348902             |
|**Tiled 2.5D AABB**     |**1.088102**             |
|Tiled DICE          |1.761338             |
|Tiled DICE 2.5D     |1.769428             |
|Tiled DICE 2.5D AABB|1.229065             |
|Tiled INTEL         |1.725123             |
|Clustered           |1.510212             |

![DeferredGeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183859592-670cec09-919f-4625-9d89-ed182bc5b59f.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |0.148422             |
|Tiled               |0.147975             |
|Tiled 2.5D          |0.148059             |
|Tiled 2.5D AABB     |0.148236             |
|Tiled DICE          |0.147960             |
|Tiled DICE 2.5D     |0.147798             |
|Tiled DICE 2.5D AABB|0.148064             |
|Tiled INTEL         |0.147741             |
|Clustered           |0.354540             |

![DeferredLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183859630-03685cd4-dd76-4e19-8778-ced40fafdc86.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |8.397997             |
|Tiled               |3.190026             |
|Tiled 2.5D          |3.200823             |
|**Tiled 2.5D AABB**     |**0.939844**             |
|Tiled DICE          |1.613355             |
|Tiled DICE 2.5D     |1.621610             |
|Tiled DICE 2.5D AABB|1.080978             |
|Tiled INTEL         |1.577360             |
|Clustered           |1.155649             |

* Optimized & Clustered Pipelines (without the first few frames for the scene render graph)

![DeferredSceneRenderOptimizedDurations](https://user-images.githubusercontent.com/27753696/183858174-ed89714a-808f-4a16-8139-19b0b3bd6ebe.png)

![DeferredOpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/183859686-90b789d7-09ef-4576-a834-0df43f86e602.png)

![DeferredGeometryPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/183859614-cca5670d-7aef-48bb-8349-56635b43877b.png)

![DeferredLightingPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/183859640-d996a519-e356-4390-9f16-d852d06823c2.png)

#### The Rest

![DeferredDefaultDurations](https://user-images.githubusercontent.com/27753696/183858110-71810826-55e2-4e9d-ba5a-b99b6c160b40.png)

![DeferredT‎iledDurations](https://user-images.githubusercontent.com/27753696/183858268-29e94022-8c51-4715-9c00-32870ac58193.png)

![DeferredT‎iled2_5dDurations](https://user-images.githubusercontent.com/27753696/183858197-65b69ee4-4278-4866-9b89-0231333b40d8.png)

![DeferredT‎iled2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183858189-99771688-b3e9-4027-91c9-a8be9ee3139e.png)

![DeferredTiledDiceDurations](https://user-images.githubusercontent.com/27753696/183858254-679e56c8-0951-4c0f-a888-ab300cc18d9a.png)

![DeferredT‎iledDice2_5dDurations](https://user-images.githubusercontent.com/27753696/183858235-b7f5a210-c493-4045-9ce9-42b62337225a.png)

![DeferredT‎iledDice2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183858209-d99fbe5c-1c4d-4e5c-8e67-125239dc82e1.png)

![DeferredTiledIntelDurations](https://user-images.githubusercontent.com/27753696/183858299-a50ef1fc-aad7-4b55-87dd-d7e4d7fdd985.png)

![DeferredClusteredDurations](https://user-images.githubusercontent.com/27753696/183858101-340715ca-6acf-48c6-a8bc-61ee2aafe306.png)

### Thin GBuffer Pipelines

* All Thin GBuffer Pipelines (without the first few frames for the scene render graph)

![ThinGBufferSceneRenderDurations](https://user-images.githubusercontent.com/27753696/183866453-376c20a8-bac3-430e-b735-f68100ca6cba.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |9.508002             |
|Tiled               |4.498955             |
|Tiled 2.5D          |4.406810             |
|**Tiled 2.5D AABB**     |**1.916323**             |
|Tiled DICE          |2.699808             |
|Tiled DICE 2.5D     |2.771750             |
|Tiled DICE 2.5D AABB|1.921777             |
|Tiled INTEL         |2.683750             |
|Clustered           |2.967890             |

![ThinGBufferOpaqueDurations](https://user-images.githubusercontent.com/27753696/183866436-276da056-fd49-44aa-95bb-a85ce51228e9.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |8.467719             |
|Tiled               |3.372193             |
|Tiled 2.5D          |3.331978             |
|**Tiled 2.5D AABB**     |**0.969980**             |
|Tiled DICE          |1.751488             |
|Tiled DICE 2.5D     |1.825765             |
|Tiled DICE 2.5D AABB|1.147280             |
|Tiled INTEL         |1.718567             |
|Clustered           |1.408172             |

![ThinGBufferGeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183866503-0c280024-7c35-4286-8392-8be31408357e.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |0.135735             |
|Tiled               |0.135767             |
|Tiled 2.5D          |0.135703             |
|Tiled 2.5D AABB     |0.135569             |
|Tiled DICE          |0.135496             |
|Tiled DICE 2.5D     |0.135438             |
|Tiled DICE 2.5D AABB|0.135579             |
|Tiled INTEL         |0.134906             |
|Clustered           |0.276138             |

![ThinGBufferLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183866478-867e3481-e0f7-4085-bb32-6a3b1a2e1730.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |8.331956             |
|Tiled               |3.236405             |
|Tiled 2.5D          |3.196253             |
|**Tiled 2.5D AABB**     |**0.834388**             |
|Tiled DICE          |1.615967             |
|Tiled DICE 2.5D     |1.690304             |
|Tiled DICE 2.5D AABB|1.011678             |
|Tiled INTEL         |1.583640             |
|Clustered           |1.132012             |

* Optimized & Clustered Pipelines (without the first few frames for the scene render graph)

![ThinGBufferSceneRenderOptimizedDurations](https://user-images.githubusercontent.com/27753696/183866386-d5338ec4-ad29-4bde-855f-8c7ac276b41b.png)

![ThinGBufferOpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/183866415-5069e8ff-4397-42f0-a931-80bf71a1bed3.png)

![ThinGBufferGeometryPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/183866486-1143906c-5b87-4ca4-8239-5b14efa3ab6f.png)

![ThinGBufferLightingPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/183866466-68e9a944-5a37-4c28-8e53-be01e3d1ce09.png)

#### The Rest

![ThinGBufferDefaultDurations](https://user-images.githubusercontent.com/27753696/183866556-95cbd2ad-67a0-40a6-9426-9275a9d2a2c6.png)

![ThinGBufferT‎iledDurations](https://user-images.githubusercontent.com/27753696/183866837-4657a6bf-89a4-4f1f-a7a4-6f4292203815.png)

![ThinGBufferT‎iled2_5dDurations](https://user-images.githubusercontent.com/27753696/183866605-8b26be40-9f04-4fe2-997d-6d9e4eaa73d6.png)

![ThinGBufferT‎iled2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183866618-2841ec73-5e0d-4744-b608-abc748823791.png)

![ThinGBufferTiledDiceDurations](https://user-images.githubusercontent.com/27753696/183866639-65bbe11b-c330-46d6-b67e-2ed22b4f5fc4.png)

![ThinGBufferT‎iledDice2_5dDurations](https://user-images.githubusercontent.com/27753696/183866653-fa8670db-d816-436b-bb05-de8dafec2983.png)

![ThinGBufferT‎iledDice2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183866666-4d59e5f1-9230-4b63-ae91-693e840a542d.png)

![ThinGBufferTiledIntelDurations](https://user-images.githubusercontent.com/27753696/183866895-6fca3f0b-cc0d-452c-bdf2-07590e3f3219.png)

![ThinGBufferClusteredDurations](https://user-images.githubusercontent.com/27753696/183866573-d56e0aad-4574-41e4-aeef-0e08bd79b0ad.png)

### Killzone Buffer vs Thin GBuffer Comparison

![OpaqueDurations](https://user-images.githubusercontent.com/27753696/183870183-96cd9506-8619-49fc-80d6-c646ee4f1561.png)

![OpaqueTiledDurations](https://user-images.githubusercontent.com/27753696/183870194-f331f4c9-f269-4ff8-9756-a8696bc73964.png)

![GeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183870272-f5b24982-6f24-4067-abd7-1f459413dde4.png)

![GeometryPhaseTiledDurations](https://user-images.githubusercontent.com/27753696/183870283-085042d3-1ae5-49c5-a739-479d7050a1d9.png)

![LightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183870253-f2f7d296-aa7e-4ecb-b3e5-6503f44ea632.png)

![LightingPhaseTiledDurations](https://user-images.githubusercontent.com/27753696/183870219-4cceb5bf-aa3d-4bc3-a157-7c2b8d863440.png)

# 08.11

## Forward Pipelines

* All Forward Pipelines (without the first few frames for the scene render graph)

![ForwardSceneRenderDurations](https://user-images.githubusercontent.com/27753696/184051721-0da55e6b-1037-4c0f-b79b-4095a79f3804.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |9.964964             |
|Tiled               |4.654980             |
|Tiled 2.5D          |4.633153             |
|Tiled 2.5D AABB     |**2.036512**         |
|Clustered           |3.032888             |

![ForwardOpaqueDurations](https://user-images.githubusercontent.com/27753696/184051760-f6e412be-4202-46a0-8775-6882ab2b6f09.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |9.076647             |
|Tiled               |3.699028             |
|Tiled 2.5D          |3.668801             |
|**Tiled 2.5D AABB** |**1.131403**         |
|Clustered           |1.617670             |

![ForwardLightAssignmentDurations](https://user-images.githubusercontent.com/27753696/184051771-96391956-c14f-47ca-a31d-785a7a96dbb0.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Default             |8.397997             |
|Tiled               |0.085854             |
|Tiled 2.5D          |0.096048             |
|**Tiled 2.5D AABB** |**0.073236**         |
|Clustered           |0.557746             |

* Optimized & Clustered Pipelines (without the first few frames for the scene render graph)

![ForwardSceneRenderOptimizedDurations](https://user-images.githubusercontent.com/27753696/184051787-1cfd13a5-4213-4eba-808e-5c9a133af046.png)

![ForwardOpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/184051791-986b0ca0-afb3-45b4-be31-5e85bc5e16aa.png)

#### The Rest

![ForwardDefaultDurations](https://user-images.githubusercontent.com/27753696/184051798-d75590d8-ec8d-43a0-8809-332de89e2ee1.png)

![Forward+Durations](https://user-images.githubusercontent.com/27753696/184051811-965c861e-0228-4708-bd4b-869fb5259e88.png)

![Forward+2_5dDurations](https://user-images.githubusercontent.com/27753696/184051815-0808256f-cebe-4b59-9443-53cb8254de2b.png)

![Forward+2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/184051823-ffee4417-619c-41c5-8326-959932b92afb.png)

![ForwardClusteredDurations](https://user-images.githubusercontent.com/27753696/184051828-b8fe176c-54ea-4aba-9075-0a68a122710d.png)

## Overall Comparisons

* Opaque

![OpaqueDurations](https://user-images.githubusercontent.com/27753696/184054252-1ad3074e-11df-4b71-bc3a-6c10a3df7df2.png)

|Pipeline                          |Average Duration (ms)|
|----------------------------------|---------------------|
|Forward Clustered                 |1.617670             |
|Forward+ 2.5D AABB                |1.131403             |
|Deferred Clustered                |1.510212             |
|Deferred Tiled 2.5D AABB          |1.088102             |
|Deferred Tiled DICE 2.5D AABB     |1.229065             |
|Thin G-Buffer Clustered           |1.408172             |
|**Thin G-Buffer Tiled 2.5D AABB** |**0.969980**         |
|Thin G-Buffer DICE Tiled 2.5D AABB|1.147280             |

![OpaqueTiledDurations](https://user-images.githubusercontent.com/27753696/184054258-35d8f5a9-107b-4f47-adfc-01a10624df26.png)

* Light Assignment / Culling

![LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184625764-35c88d83-9633-41e6-9f88-ca7a887e003d.png)

Hardware: RTX 3060 Laptop

|Pipeline                     |Average Duration (ms)|
|-----------------------------|---------------------|
|Thin G-Buffer Clustered      |2.711307             |
|**Thin G-Buffer Tiled**      |**0.178250**         |
|Thin G-Buffer Tiled 2.5D     |0.237346             |
|Thin G-Buffer Tiled 2.5D AABB|0.212892             |

## Results

### Forward Pipelines

#### 1. Forward Rendering's baseline case is the fastest

[Pesce14](#Pesce14)

![DefaultDurations](https://user-images.githubusercontent.com/27753696/184052344-b49eb532-4224-422c-9cc3-dcb927828809.png)

|Pipeline            |Average Duration (ms)|
|--------------------|---------------------|
|Forward             |9.076647             |
|Deferred            |8.546436             |
|Thin G-Buffer       |8.467719             |

The result from my test:

**Thin G-Buffer Deferred Rendering's baseline case is the fastest**

#### 2. Forward Rendering requires the least memory necessary

* Least memory necessary (least bandwidth, at least in theory). <sup>[Pesce14](#Pesce14)</sup>
* Low storage overhead<sup>[Olsson15](#Olsson15)</sup>

|Pipelines             |Additional Memory|
|----------------------|-----------------|
|Forward               |0                |
|Forward+              |69,568 (depth bounds) + 22,272 (light buffer) + 100,051,200 (light grid) = 100,143,040|
|Forward Clustered     |4,177,920 (light cluster AABB) + 22,272 (light buffer) + 3,201,638,400 (light cluster) = 3,205,838,592|
|Thin GBuffer          |24,883,200 (G-Buffers)|
|Thin GBuffer Tiled    |69,568 (depth bounds) + 22,272 (light buffer) + 100,051,200 (light grid) + 24,883,200 (G-Buffers) = 125,026,240|
|Thin GBuffer Clustered|4,177,920 (light cluster AABB) + 22,272 (light buffer) + 3,201,638,400 (light cluster) + 24,883,200 (G-Buffers) = 3,230,721,792|

#### 3. Memory footprint of all inputs

* Everything must be resident at the same time!<sup>[Lauritzen10](#Lauritzen10)</sup>

|Pipelines             |Additional Memory|Total Memory Footprint (excluding textures, SSAO, shadow map)|
|----------------------|-----------------|-------------------------------------------------------------|
|Forward               |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) = 113,400,984 (x29)|3,288,628,536|
|Forward+              |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 100,051,200 (Light Grid) = 213,452,184 (x29)|5,821,366,272|
|Forward Clustered     |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) + 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 3,201,638,400 (Light Cluster) = 3,315,039,384 (x29)|96,136,142,136|
|Thin GBuffer          |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 136,074,880 (Lighting x1)|136,074,880|
|Thin GBuffer Tiled    |2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 100,051,200 (Light Grid) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 236,126,535 (Lighting x1)|236,126,080|
|Thin GBuffer Clustered|2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 
|Thin GBuffer Tiled DICE|2,115,096 (3 Textures) + 2,211,712 (SSAO) + 8,388,608 (Shadow Map) = 12,715,416 (Geometry x29) / 22,272 (Light Buffer) + 100,663,296 (Light Shadow Array) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 136,074,880 (Lighting x1)|136,074,880|
100,663,296 (Light Shadow Array) + 3,201,638,400 (Light Cluster) + 10,506,112 (Depth) + 24,883,200 (G-Buffers) = 3,337,713,280 (Lighting x1)|3,337,713,280|

#### 4. Forward+ requires less memory traffic than compute-based deferred lighting

* In theory – no deferred variants can beat Forward+ in terms of memory traffic<sup>[HaradaMcKeeYang12](#HaradaMcKeeYang12)</sup>

|Pipelines              |Reads (excluding textures, SSAO, shadow map)|Writes                                                                   |Total Memory Traffic|
|-----------------------|--------------------------------------------|-------------------------------------------------------------------------|---|
|Forward                |3,288,628,536                               |8,294,400 (Color) + 16,588,800 (Normal) = 24,883,200 (x29) => 721,612,800|4,010,241,336|
|Forward+               |5,821,366,272                               |721,612,800                                                              |6,542,979,072|
|Forward Clustered      |96,136,142,136                              |721,612,800                                                              |96,857,754,936|
|Thin GBuffer           |136,074,880                                 |24,883,200 (G-Buffers) (x29) + 8,294,400 (Color x1) = 729,907,200        |865,982,080|
|Thin GBuffer Tiled     |236,126,080                                 |729,907,200                                                              |966,033,280|
|Thin GBuffer Tiled DICE|136,074,880                                 |729,907,200                                                              |865,982,080|
|Thin GBuffer Clustered |3,337,713,280                               |729,907,200                                                              |4,067,620,480|

### Deferred Pipelines

#### 1. Lighting costs are independent of scene complexity

* Lighting cost is independent of scene complexity.<sup>[Koonce07](#Koonce07)</sup>
* When using deferred buffers, adding more layers of effects generally results in a linear, fixed cost per frame for additional full-screen post-processing passes regardless of the number of models on screen, whereas the same effect with forward rendering exhibits an exponential cost behavior.<sup>[FilionMcNaughton08](#FilionMcNaughton08)</sup>
* Less draw calls, fewer shader permutations, one or few lighting shaders that can be hand-optimized well.<sup>[Pesce14](#Pesce14)</sup>

![Forward+2_5dAabbLightAssignmentDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330973-b18dac8a-7438-4768-b80f-d2e7641b33a2.png)

![ForwardClusteredOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330995-ba4bed1f-9c11-46e7-92be-e3f80ecfaf41.png)

![Forward+2_5dAabbDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330977-ad9cd3a8-9420-4f2d-aeef-45bf9c3558ef.png)

![ForwardClusteredLightAssignmentDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330993-59ed0d18-ff0b-4b01-b990-1eca9f763d57.png)

![DeferredT‎iled2_5dAabbOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330896-485e5331-2a7a-45f0-8780-06a01de7f83f.png)

![DeferredT‎iled2_5dAabbGeometryPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330870-758098c7-40ac-4af1-b2aa-c2c80c12c951.png)

![DeferredT‎iled2_5dAabbLightingPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330875-7487e7ce-dc02-4b8d-9cfc-aaa7e84a6824.png)

![DeferredClusteredOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330925-eac4222e-3928-4b1e-9d8a-1e360a10312e.png)

![DeferredClusteredGeometryPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330921-61609514-be33-40a6-9fec-84576bb95dc7.png)

![DeferredClusteredLightingPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184330922-6a0e1530-40d1-40c5-9e4f-43ed89e1419c.png)

![ThinGBufferT‎iled2_5dAabbOpaqueDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331069-2b4a8902-3379-45e1-84aa-e15dbf758046.png)

![ThinGBufferT‎iled2_5dAabbGeometryPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331074-af7c6039-01f4-4929-8315-55acc5410209.png)

![ThinGBufferT‎iled2_5dAabbLightingPhaseDurationsByResolution](https://user-images.githubusercontent.com/27753696/184331078-10ca13eb-776e-4301-94b8-3c31ab2dd9e3.png)

#### 2. Fewer draw calls

* There is no additional render passes on geometry for lighting, resulting in fewer draw calls and fewer state changes required to render the scene.<sup>[Koonce07](#Koonce07)</sup>

|Pipeline           |Opaque Draw Calls|
|-------------------|-----------------|
|Forward            |29               |
|Forward+           |29               |
|Forward+ 2.5D      |29               |
|Forward+ 2.5D AABB |29               |
|Forward Clustered  |29               |
|Deferred Clustered |30               |

#### 3. Bandwidth issue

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

#### 4. Accessing lighting-related textures might be less cache-coherent

* Accessing lighting related textures (gobos, cubemaps) might be less cache-coherent.<sup>[Pesce14](#Pesce14)</sup>

### Thin G-Buffer

#### 1. Less bandwidth/memory than Deferred

* Deferred Rendering for less BW/Memory than vanilla<sup>[SousaWenzelRaine13](#SousaWenzelRaine13)</sup>

### Tiled Shading

#### 1. Fastest

* Fastest and most flexible<sup>[Lauritzen10](#Lauritzen10)</sup>
* High performance<sup>[Olsson15](#Olsson15)</sup>

![OpaqueTiledVsDefaultDurations](https://user-images.githubusercontent.com/27753696/184581828-7283c981-12a1-469d-ae22-a5ae41cc55ed.png)

#### 2. Low bandwidth

* Constant & absolute minimal bandwidth<sup>[Andersson09](#Andersson09)</sup>
* Low bandwidth<sup>[Olsson15](#Olsson15)</sup>

#### 3. Depth discontinuities

* Depth discontinuities<sup>[Olsson15](#Olsson15)</sup>
* Suffers from depth discontinuities<sup>[Drobot17](#Drobot17)</sup>

* Density Tiled vs Tiled 2.5D AABB vs Clustered
![ThinGBufferTiledLightDensity](https://user-images.githubusercontent.com/27753696/184522370-faceb111-534e-4f0f-82e8-5c1eaafc0ba5.png)

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184522367-57985816-719a-46f9-a6e3-a4ee6e863c64.png)

![ThinGBufferClusteredLightDensity](https://user-images.githubusercontent.com/27753696/184522374-485ef1a5-0231-4479-a70e-36e205d0d912.png)

* False Positive Rate Tiled vs Tiled 2.5D AABB vs Clustered

![ThinGBufferTiledFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522387-04f6b10f-e92a-4543-91c4-2a0391b77ab5.png)

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522362-47661c5c-1d01-44aa-8e0e-b32d5d5e17bf.png)

![ThinGBufferClusteredFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522373-d44c6523-3034-4715-8904-bd1d31b24a45.png)

#### 4. Culling overhead for small light sources

* Culling overhead for small light sources<sup>[Andersson09](#Andersson09)</sup>

![ThinGBufferTiledLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585461-1c5791d7-7cd8-4a83-a2c0-97186efc2280.png)

![ThinGBufferTiledDiceLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585473-65ac2ba5-c246-4868-80af-9a2717fae641.png)

![ClusteredLightAssignmentCullingDurationByLightSize](https://user-images.githubusercontent.com/27753696/184585445-7a71af92-c40e-40d5-afe2-01589469c923.png)

#### 5. UAV writing might be slower than standard PS

* UAV writing might be slower than standard PS<sup>[Andersson09](#Andersson09)</sup>

![ThinGBufferCSvsPSOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184520092-6c1c7dbe-7184-4048-8c37-b6c6321f450e.png)

#### 6. Frustum-primitive tests are either too coarse or too slow

* Frustum primitive culling not accurate, creates false positives<sup>[Schulz14](#Schulz14)</sup>
* Frustum-primitive tests are either too coarse or too slow<sup>[Zhdan16](#Zhdan16)</sup>

![ThinGBufferFrustumVsAABBOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184520126-5fcb56af-584b-4465-8fd3-ac19d4f44259.png)

* Light Density Frustum vs AABB

![ThinGBufferT‎iled2_5dLightDensity](https://user-images.githubusercontent.com/27753696/184522170-5745b4cd-dd8b-48ae-afe5-c4ac0bad638a.gif)

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184521349-f9c278b7-05fc-47e9-ac03-84fabbaa2e74.gif)

* False Positive Rate Frustum vs AABB

![ThinGBufferT‎iled2_5dFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184521583-11b350ea-d00e-4a2b-99d2-46136360676e.gif)

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184521465-14455ace-96f5-43af-9ff7-1ff477c89f6b.gif)

### Clustered Shading

#### 1. Performance is typically the same or better than Tiled

* Performance: Typically same or better than Tiled Deferred<sup>[Persson15](#Persson15)</sup>

![ThinGBufferClusteredVsTiledOpaqueRenderDuration](https://user-images.githubusercontent.com/27753696/184522227-a0f51085-721e-41d7-af3b-881b104eec2e.png)

#### 2. No depth discontinuities

* Performance: Depth continuities? "It just works"<sup>[Persson15](#Persson15)</sup>

* Density Tiled vs Tiled 2.5D AABB vs Clustered
![ThinGBufferTiledLightDensity](https://user-images.githubusercontent.com/27753696/184522370-faceb111-534e-4f0f-82e8-5c1eaafc0ba5.png)

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184522367-57985816-719a-46f9-a6e3-a4ee6e863c64.png)

![ThinGBufferClusteredLightDensity](https://user-images.githubusercontent.com/27753696/184522374-485ef1a5-0231-4479-a70e-36e205d0d912.png)

* False Positive Rate Tiled vs Tiled 2.5D AABB vs Clustered

![ThinGBufferTiledFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522387-04f6b10f-e92a-4543-91c4-2a0391b77ab5.png)

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522362-47661c5c-1d01-44aa-8e0e-b32d5d5e17bf.png)

![ThinGBufferClusteredFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184522373-d44c6523-3034-4715-8904-bd1d31b24a45.png)

# 4. Optimizations

## Clustered Shading Optimizations

### Analysis

![LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184626204-6e61d420-668d-4ba6-b26f-dc5b75a66f63.png)

**Problem 1: Clustered light assignment / culling takes too much time**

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

**Problem 4: Light Assignment / Culling is the bottleneck**

## Solutions

### 1. Heuristic Light Cluster Size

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

### 2. Try Different Cluster Sizes

#### 64 x 64 x 16

![Clustered64x64x16LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184631422-d2bc23e7-3632-449a-8efd-aa218637465c.png)

![Clustered64x64x16OpaqueDuration](https://user-images.githubusercontent.com/27753696/184631428-63140f25-00f2-4880-9aea-b992f2c098af.png)

#### 64 x 64 x 32

![Clustered64x64x32LightAssignmentCullingDuration](https://user-images.githubusercontent.com/27753696/184631763-74441dcb-90e2-4b0d-9038-aa8232e11cb2.png)

![Clustered64x64x32OpaqueDuration](https://user-images.githubusercontent.com/27753696/184631772-5645db0a-2bf8-4c3e-8e4e-8f0a9e9baad4.png)


* Light Density Tiled 2.5D AABB vs Clustered

![ThinGBufferT‎iled2_5dAabbLightDensity](https://user-images.githubusercontent.com/27753696/184632653-3437a3de-875e-47da-8be6-f8d5e85d4f38.gif)

![Cluster64x64x32LightDensity](https://user-images.githubusercontent.com/27753696/184632623-5419afc8-8276-4950-905f-f92be1d96d51.gif)

* False Positive Rate Tiled 2.5D AABB vs Clustered

![ThinGBufferT‎iled2_5dAabbFalsePositiveRate](https://user-images.githubusercontent.com/27753696/184632683-2e89b7fd-044a-4485-b356-d3bdad273d43.gif)

![Cluster64x64x32FalsePositiveRate](https://user-images.githubusercontent.com/27753696/184632631-7fe8f373-74ec-45b2-8bb7-edb6f70b97ea.gif)

# 5. Conclusions

# References

<a id="Andersson09" href="https://www.ea.com/frostbite/news/parallel-graphics-in-frostbite-current-future">Parallel Graphics in Frostbite - Current Future</a>. [Johan Andersson](https://www.linkedin.com/in/repii/), [DICE](https://www.dice.se/) / [Embark Studios](https://www.embark-studios.com/). 
SIGGRAPH 2009: Beyond Programmable Shading Course.<br>
<a id="Calver03" href="https://www.beyond3d.com/content/articles/19/1">Photo-realistic Deferred Lighting</a>. [Dean Calver](https://www.linkedin.com/in/deanoc/), [Climax](https://www.climaxstudios.com/) / [Snapshot Games](https://www.snapshotgames.com/). [Beyond3D](https://www.beyond3d.com/).<br>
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