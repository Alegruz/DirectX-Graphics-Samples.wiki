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
3. Frustum-primitive tests are either too coarse or too slow

### 2.2.1. 2.5D Culling

One of the key disadvantages of tiled shading is **depth continuity**. When there are multiple lights in a single tile that are scattered on the z-axis, there would be some light sources that don't really contribute to the fragments of interest. One way to cull out these lights is to subdivide a tile into 32 slices through the z-axis. Before we perform a light intersection, we create a bit mask indicating in which slice the geometries reside. By the time we perform light intersection tests, we also set the bits of the slices that intersect with the light source. If a bit from the light intersection test matches with the bit mask from the geometry, then the according light source actually does contribute to the shading. If not, cull out the light.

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

## 2.3. Forward Clustered Rendering

Clustered shading is a higher-dimensional tiled shading such that tiled shading performs screen subdivision in 2-dimension, but clustered shading performs it in 3-dimension, including the z-axis. By subdividing the depth domain, depth pre-pass can be avoided.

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

Advantages:
1. Fastest and most flexible<sup>[Lauritzen10](#Lauritzen10)</sup>
2. Low bandwidth<sup>[Olsson15](#Olsson15)</sup>

Disadvantages:
1. UAV writing might be slower than standard PS<sup>[Andersson09](#Andersson09)</sup>

# 3. Analysis

# 4. Optimizations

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
<a id="Lauritzen10" href="https://www.intel.com/content/www/us/en/developer/articles/technical/deferred-rendering-for-current-and-future-rendering-pipelines.html">Deferred Rendering for Current and Future Rendering Pipelines</a>. [Andrew Lauritzen](https://dl.acm.org/profile/81310499387), [Intel Corporation](https://www.intel.com/content/www/us/en/homepage.html). SIGGRAPH 2010: Beyond Programmable Shader Course.<be>
<a id="Pesce14" href="http://c0de517e.blogspot.com/2014/09/notes-on-real-time-renderers.html">Notes on Real-Time Renderers</a>. [Angelo Pesce](http://c0de517e.blogspot.com/), [Activision](https://www.activision.com/) / [Roblox](https://www.roblox.com/). [C0DE517E Blog](http://c0de517e.blogspot.com/).<be>
<a id="Olsson15" href="https://efficientshading.com/wp-content/uploads/s2015_introduction.pdf">Introduction to Real-Time Shading with Many Lights</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [SIGGRAPH 2015: Real-Time Many-Light Management and Shadows with Clustered Shading Course](http://s2015.siggraph.org/attendees/courses/sessions/real-time-many-light-management-and-shadows-clustered-shading.html).<br>
<a id="OlssonBilleterAssarsson13" href="https://efficientshading.com/2013/01/01/tiled-forward-shading/">Tiled Forward Shading</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [Markus Billeter](https://www.linkedin.com/in/markus-billeter-92b89a107/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [University of Leeds](https://www.leeds.ac.uk/). [Ulf Assarsson](http://www.cse.chalmers.se/~uffe/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx). [GPU Pro 4](http://gpupro.blogspot.com/2012/11/gpu-pro-4-book-cover.html).<br>
<a id="Shishkovtsov05" href="https://developer.nvidia.com/gpugems/gpugems2/part-ii-shading-lighting-and-shadows/chapter-9-deferred-shading-stalker">Deferred Shading in S.T.A.L.K.E.R.</a>. [Oleksandr Shyshkovtsov](https://www.linkedin.com/in/olesshishkovtsov/), [GSC Game World](https://www.gsc-game.com/) / [4A Games](https://www.4a-games.com.mt/). [GPU Gems 2](https://developer.nvidia.com/gpugems/gpugems2/inside-front-cover).<br>
<a id="SousaWenzelRaine13" href="https://www.crytek-hq.com/crytek/crytek-news/1509-the-rendering-technologies-of-crysis-3">The Rendering Technologies of Crysis 3</a>. [Tiago Sousa](https://www.linkedin.com/in/tsousa/), [Crytek](https://www.crytek.com/) / [id Software](https://www.idsoftware.com/). [Carsten Wenzel](https://www.linkedin.com/in/cwenzel/), [Crytek](https://www.crytek.com/) / [Cloud Imperium Games](https://cloudimperiumgames.com/). [Chris Raine](https://www.linkedin.com/in/christopher-raine-46a9654/), [Crytek](https://www.crytek.com/). [GDC 2013](https://www.gdcvault.com/free/gdc-13/).<br>
<a id="StewartThomas13" href="https://www.gdcvault.com/play/1017627/Advanced-Visual-Effects-with-DirectX">Tiled Rendering Showdown: Forward++ vs. Deferred Rendering</a>. [Jason Stewart](https://www.linkedin.com/in/jasonestewart/), [AMD](https://www.amd.com/en). [Gareth Thomas](https://www.linkedin.com/in/gareth-thomas-032654b/), [AMD](https://www.amd.com/en). [GDC 2013](https://www.gdcvault.com/free/gdc-13/).<br>