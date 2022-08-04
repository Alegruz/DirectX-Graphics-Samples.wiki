Welcome to the DirectX-Graphics-Samples wiki!

# Log

## 07.11

Implemented simple GBuffer Pre Light Pass

Due to space transformation issues, implementing light pass is currently not working

## 07.12

Implemented simple GBuffer Light Pass

## 07.13

Implemented Fullscreen Quad GBuffer.

Studied deferred rendering more in-depth.

## 07.14

Implemented Killzone 2 style G-Buffer

* RT0: (R8G8B8A8) LightAccumulation.RGB, glossiness
* RT1: (R16G16B16A16) Normal.XYZ, 1
* RT2: (R8G8B8A8) MotionVector.RGB, specular intensity
* RT3: (R8G8B8A8) DiffuseAlbedo.RGB

## 07.15

Studied light shading techniques
* Tiled Shading (Forward+)
* Clustered Shading

## 07.18

* Implemented simple draft for clustered shading

## 07.19

* Improved clustered shading by normalizing depth

### Forward Shading

* Forward+ (Forward Shading + Tiled Shading)

![Forward+](https://user-images.githubusercontent.com/27753696/179674993-0115d56e-38a1-4b20-a863-7481b529bdf7.png)

### Deferred Shading

* Tiled Shading

![DeferredClustered](https://user-images.githubusercontent.com/27753696/179674985-c059c216-1c18-4439-9aba-922ab9e9cebc.png)

* Clustered Shading (Frustum based)

![DeferredTiled](https://user-images.githubusercontent.com/27753696/179674991-9d2313fe-f13c-4177-86a8-333abac2f604.png)

* CPU-Based Clustered Shading (World space based) (Failing)

![DeferredClusteredCpu](https://user-images.githubusercontent.com/27753696/179675407-e4963e87-8c95-43ef-8b78-bd2dc36832d7.png)

### References

* [Clustered Deferred and Forward Shading](https://diglib.eg.org/bitstream/handle/10.2312/EGGH.HPG12.087-096/087-096.pdf?sequence=1&isAllowed=y). Ola Olsson, Markus Billeter, Ulf Assarsson.
* [Clustered Shading](https://www.humus.name/index.php?page=3D). Emil Persson.
* [A Primer on Efficient Rendering Algorithms & Clustered Shading](http://www.aortiz.me/2018/12/21/CG.html). Ángel Ortiz.
* [Volume Tiled Forward Shading](https://www.3dgep.com/volume-tiled-forward-shading/). Jeremiah van Oosten.

## 07.20

* Light flickering issue when using deferred shading

* Forward+

![12-07-47](https://user-images.githubusercontent.com/27753696/179887755-120f5b66-c5c3-4e3b-86e5-117a2c9d6522.gif)

* Deferred Tiled

![12-07-56](https://user-images.githubusercontent.com/27753696/179887763-e5bc6848-693c-422e-934b-887b7164d79c.gif)

* Deferred Clustered

![12-08-03](https://user-images.githubusercontent.com/27753696/179887764-65c59d5e-1d5f-4a50-93bc-51a6dd297c25.gif)

## 07.21

### CS based tiled shading

* Implemented CS tiled deferred shading based on DICE's SIGGRAPH 2009 Beyond Programmable Shading course on [Parallel Graphics in Frostbite - Current Future](https://www.ea.com/frostbite/news/parallel-graphics-in-frostbite-current-future)
* CS is performed per pixel
    * tiling and light shading is all done in CS
* Light flickering issue is also resolved in this version

* Deferred Tiled

![11-57-48](https://user-images.githubusercontent.com/27753696/180120819-e42a94af-877a-4792-b6a4-dedd9ee9884c.gif)

* Deferred Clustered

![11-58-44](https://user-images.githubusercontent.com/27753696/180120829-661c262c-eb84-4be7-9d67-f269bd9bad3b.gif)

* Deferred Tiled (DICE)

![11-59-46](https://user-images.githubusercontent.com/27753696/180120834-d2f33fb1-1e9f-4d77-8109-e3a33de45e51.gif)

### HDR issue

* Forward+

![Forward+HDR](https://user-images.githubusercontent.com/27753696/180121428-cb3a0b81-874e-43d1-acbb-fcfbdecfa115.png)

* Deferred Tiled (DICE)

![DeferredDICEHDR](https://user-images.githubusercontent.com/27753696/180121418-c6b2f27e-6ab9-4147-98f5-08511112ff7c.png)

Current G-Buffer uses a simple L-Buffer where we store diffuse, ambient, and AO light into a R8G8B8A8 format. When such light exceeds 1.0f, the format cuts the value, which affects the HDR accumulation.

* Solution: Set L-Buffer's format to R11G11B10 format and move glossiness term to RT 3's alpha channel.

* Forward+

![Forward+HDR01](https://user-images.githubusercontent.com/27753696/180127336-8ec148d8-010f-40bc-9656-f1eb77d5d4d0.png)

* Deferred Tiled (DICE)

![DeferredDICEHDR01](https://user-images.githubusercontent.com/27753696/180127348-258047bc-7dda-4f63-bcd2-6da7e3d20906.png)

## 07.22

### DICE's Compute Shader-based Tiled Shading to Clustered Shading

The original method uses a thread per pixel. However, the clustered shading has to perform depth slicing.

I had two options:

1. Perform a number of z slices threads per pixel
2. Perform z slicing in a thread per pixel

The first method was very inefficient for the shading was performed per pixel, per slice, which also resulted in incorrect shading results.

The second method required too much group synchronization to calculate the cluster's min/max depth bounds to determine the bounding box.

Clustered shading compute shader thus should only perform light culling and hashing.

### Performance Comparison

* Forward+

![Forward+Performance](https://user-images.githubusercontent.com/27753696/180367971-4d2fe8ad-7ede-41b7-9b99-1dc76b5308b5.gif)

* Deferred Tiled

![DeferredTiledPerformance](https://user-images.githubusercontent.com/27753696/180367979-8ea53b98-6b40-4e2d-84f6-ab7640e13618.gif)

* Deferred Tiled using Compute Shader for shading (DICE version)

![DeferredTiledComputeShaderPerformance](https://user-images.githubusercontent.com/27753696/180367985-d833daad-56bc-42bb-b00c-8adb511e17e8.gif)

New flickering issue spotted in DICE's version

* Deferred Clustered

![DeferredClusteredPerformance](https://user-images.githubusercontent.com/27753696/180367994-e64dbcf2-7ffe-4851-a9ca-d9a2f6e2ef3f.gif)

### Optimization

#### Tiled Deferred Shading with 2.5 Light Culling

Based on [Harada12](https://e8040b55-a-62cb3a1a-s-sites.googlegroups.com/site/takahiroharada/storage/2012SA_2.5DCulling.pdf?attachauth=ANoY7crz6LiGa4Pg6UUy3BMrqNfxng8akXQbQQmX6zfKc8so5lMDSGuVO7d6jpoWN5pr1vFTndtY8qGT_4VgMc5_ikexCrof0i9-4cYxoUCrbtswcuGC2w_0ymMqZ3x-WVQ-4XRkD1hMLi1KO3tNpXSf-TnE-o4R1rxKxAFzeK5RS6kXj5yAje2yHKcNQf8ugsHc0ZVZYyyqWNM9WY9rBjcnx37CgAArVwe1pHr9cDHeHe4rFWYXz_w%3D&attredirects=0).

* Without 2.5 Culling

![Without2_5Culling](https://user-images.githubusercontent.com/27753696/180391732-88ee1123-7b32-462b-adb4-937bf91c95cd.gif)

* With 2.5 Culling

![With2_5Culling](https://user-images.githubusercontent.com/27753696/180391873-20aaf429-2cc2-4947-874f-fe972654e3a5.gif)

Slightly better than the original deferred shading.

## 07.25

Studied more advances in Forward+, Clustered Shading etc.

## 07.26

* Original flickering issue
  * Occurs when pixel shader in full-screen lighting phase fails to sample the lights.
  * Probable reason: Shadow map's depth and the coordinates doesn't match properly
* AABB based culling
  * Based on [an article](https://wickedengine.net/2018/01/10/optimizing-tile-based-light-culling/) regarding tile-based culling, Tiled shading now uses AABB based culling rather than frustum culling

## 07.27

### Performance Comparison

* Forward+

![Forward+](https://user-images.githubusercontent.com/27753696/181140896-3ed42aa5-70df-439b-8a7f-437151936f50.gif)

* Deferred Tiled

![DeferredTiled](https://user-images.githubusercontent.com/27753696/181140919-68658832-d7df-4422-8ead-386535743dd2.gif)

* Deferred Tiled DICE

![DeferredTiledDice](https://user-images.githubusercontent.com/27753696/181140935-ed380b27-34bd-44d8-a033-1e58eb8d4c1b.gif)

* Deferred Tiled DICE 2.5D Culling

![DeferredTiledDice2_5D](https://user-images.githubusercontent.com/27753696/181140964-2dffe10f-5c2b-44c2-a045-449e0d199a94.gif)

* Deferred Tiled DICE 2.5D Culling with AABB-based Culling

![DeferredTiledDice2_5DAABB](https://user-images.githubusercontent.com/27753696/181141011-4158e4c8-6414-494c-a12f-3ce74d9bcb81.gif)

* Deferred Tiled INTEL

![DeferredTiledIntel](https://user-images.githubusercontent.com/27753696/181141026-5dcb8efd-eb27-4b5e-912a-dafab6a28816.gif)

* Deferred Clustered

![DeferredClustered](https://user-images.githubusercontent.com/27753696/181141041-37980f42-db21-4880-8e94-72c124dae79e.gif)

## 07.28

### Light Scalability Comparison

#### Without Shadowing Cone Light

![LightScalability](https://user-images.githubusercontent.com/27753696/181684418-cc5d7c17-2451-492d-b644-78efcbb1f87a.png)

![LightScalabilityTiled](https://user-images.githubusercontent.com/27753696/181684423-32c03f48-0f60-4b76-8087-d622ea351c71.png)

![LightScalabilityTiledCulled](https://user-images.githubusercontent.com/27753696/181684425-3a68b85b-ed0f-4961-bdea-daeeaa9bcd2d.png)

![LightScalabilityClustered](https://user-images.githubusercontent.com/27753696/181684420-d2a2ca4d-b10c-4b9c-9f27-0bdfcbc55d44.png)

#### With Shadowing Cone Light

![LightScalabilityShadow](https://user-images.githubusercontent.com/27753696/181684422-de2b0da2-92d0-480a-ac6f-bcdcc0aa2c99.png)

![LightScalabilityTiledShadow](https://user-images.githubusercontent.com/27753696/181684413-79b24dc3-84d5-4766-9000-48106a0c9830.png)

![LightScalabilityTiledCulledShadow](https://user-images.githubusercontent.com/27753696/181684426-95cdc265-70d0-4d83-902f-10f13194705a.png)

![LightScalabilityClusteredShadow](https://user-images.githubusercontent.com/27753696/181684421-32ac5f0f-7118-4c7f-ad3b-4f38baec565b.png)

## 07.29

* 2.5D Culling was not working properly
    * Z boundary issue fixed.

## 08.01

* Fixing clustered shading

## 08.02

### Light Scalability Comparison

#### Frame Duration

* All Pipelines

![FrameDurationAll](https://user-images.githubusercontent.com/27753696/182324221-839237d2-7fe3-4c48-ab39-9f599e58fe6d.png)

* Only Deferred

![FrameDurationDeferred](https://user-images.githubusercontent.com/27753696/182324230-3fdc2b32-5170-4d52-a276-cc265353c2ed.png)

* Only Deferred without Default Deferred

![FrameDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182324232-d522c9d3-0fc5-48a8-a376-4f717866122a.png)

* Only Forward

![FrameDurationForward](https://user-images.githubusercontent.com/27753696/182324947-a9ed6bad-cfa2-4b94-b08c-a8309aaab1af.png)

* Only Forward without Default Forward

![FrameDurationForwardNoDefault](https://user-images.githubusercontent.com/27753696/182324236-952e953e-f83e-449f-ab88-1bcf10969727.png)

* Tiled

![FrameDurationTiled](https://user-images.githubusercontent.com/27753696/182326224-5e971275-5d08-4379-a541-5d8bd5f1d028.png)

* Tiled 2.5D Culling

![FrameDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182326228-33ae3b60-408b-4ed1-bbb6-e35ab32f4fa8.png)

* Tiled 2.5D, AABB-based Culling

![FrameDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182326230-2b07fb3f-e751-4e67-856a-b09e026afdcd.png)

* Clustered

![FrameDurationClustered](https://user-images.githubusercontent.com/27753696/182326232-3a8c3d19-5480-410f-8428-f33504749c01.png)

#### Light Phase Duration

![LightPhaseDurationDeferred](https://user-images.githubusercontent.com/27753696/182324522-32d9e9c7-00ab-4ae1-8cac-c60539ae7902.png)

* Without Default

![LightPhaseDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182324526-8b0419c6-927b-4e7c-9959-3a3b21620dd6.png)

* Tiled

![LightPhaseDurationTiled](https://user-images.githubusercontent.com/27753696/182326771-eff57ce4-80fc-492e-a3b9-eaf2684d302e.png)

* Tiled 2.5D Culling

![LightPhaseDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182326772-f94247f4-5852-4419-b465-bfd21b4ff5a8.png)

* Tiled 2.5D AABB-based Culling

![LightPhaseDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182326775-de1b96a1-7105-4672-b0f0-9b763dfeb30e.png)

* Clustered

![LightPhaseDurationClustered](https://user-images.githubusercontent.com/27753696/182326760-44dacb09-1968-4724-a833-687a9bddb23c.png)

#### Render Color Duration

* All Pipelines

![RenderColorDurationAll](https://user-images.githubusercontent.com/27753696/182325013-52bf1235-5f14-481f-9ceb-2dbb2c4d39de.png)

* Only Deferred

![RenderColorDurationDeferred](https://user-images.githubusercontent.com/27753696/182325017-a7894ad9-7dd4-47de-a36b-bfee5f66a206.png)

* Only Deferred without Default Deferred

![RenderColorDurationDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182325020-4e550b0c-0ecb-4aef-9812-e40ba0537bea.png)

* Only Forward

![RenderColorDurationForward](https://user-images.githubusercontent.com/27753696/182325022-3554b4b0-75f6-4289-91fa-223fc997713b.png)

* Only Forward without Default Forward

![RenderColorDurationForwardNoDefault](https://user-images.githubusercontent.com/27753696/182325091-b608e168-0e2e-4c73-8726-064d9de5c515.png)

* Tiled

![RenderColorDurationTiled](https://user-images.githubusercontent.com/27753696/182327414-518c4070-5a6c-410c-af5f-145ad5e5a786.png)

* Tiled 2.5D Culling

![RenderColorDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182327420-cb94814a-fa4f-4c44-bf24-da4e2f46370c.png)

* Tiled 2.5D AABB-based Culling

![RenderColorDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182327424-67ac06dc-1593-4343-9969-97f82c06be23.png)

* Clustered

![RenderColorDurationClustered](https://user-images.githubusercontent.com/27753696/182327426-53807dda-9e0d-4dc6-958a-a117bdd8107b.png)

#### Tile / Cluster Assignment Duration

* All Pipelines

![TileClusterAssignmentDurationAll](https://user-images.githubusercontent.com/27753696/182325374-245913c1-332c-43eb-bf09-cfb647b7f75c.png)

* Only Deferred

![TileClusterAssignmentDurationDeferred](https://user-images.githubusercontent.com/27753696/182325379-8d6db9c6-d353-4c4b-ab42-20e4937d2192.png)

* Only Forward

![TileClusterAssignmentDurationForward](https://user-images.githubusercontent.com/27753696/182325382-87f5f61f-11bf-4fa1-9cb9-e605aff7c4f9.png)

* Tiled

![TileClusterAssignmentDurationTiled](https://user-images.githubusercontent.com/27753696/182327926-1eff58a4-63bb-46cb-bea1-4a266f9d6a7f.png)

* Tiled 2.5D Culling

![TileClusterAssignmentDurationTiled2_5D](https://user-images.githubusercontent.com/27753696/182327931-d054f9fe-1332-464d-9b6d-22488917f260.png)

* Tiled 2.5D AABB-based Culling

![TileClusterAssignmentDurationTiled2_5DAABB](https://user-images.githubusercontent.com/27753696/182327934-71f061cf-8558-411a-b9e9-1d464b956a04.png)

* Clustered

![TileClusterAssignmentDurationClustered](https://user-images.githubusercontent.com/27753696/182327939-7a5fd3de-a1c4-4fe0-8f24-63be5d1ab84d.png)

### Performance Comparison

#### Frame Duration

* All Pipelines

![FrameDurationBarAll](https://user-images.githubusercontent.com/27753696/182502032-511cb068-6300-42d9-a67a-026e86672379.png)

* Deferred

![FrameDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182502035-44a908f3-1a20-475e-948f-b8924ba5fe57.png)

* Deferred without Default

![FrameDurationBarDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182502036-ac5e53f0-8a1a-47c0-b6fb-6df00dad130b.png)

* Forward

![FrameDurationBarForward](https://user-images.githubusercontent.com/27753696/182502037-09d1fe35-f8b9-4883-b7d5-f92c03d1400c.png)

* Forward without Default

![FrameDurationBarForwardNoDefault](https://user-images.githubusercontent.com/27753696/182502038-1aeec47c-9b12-4d1e-bcd0-7655edc53e57.png)

#### Light Phase Duration

* All Pipelines (Deferred)

![LightPhaseDurationBarAll](https://user-images.githubusercontent.com/27753696/182503588-4798c4ce-65ff-41fc-b687-a554c3992c11.png)

* Without Default

![LightPhaseDurationBarAllNoDefault](https://user-images.githubusercontent.com/27753696/182503591-1b406154-d747-4223-b478-4a700501c892.png)

* Tiled

![LightPhaseDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503593-ebfb03b0-9597-49e6-8417-2d666829b756.png)

* Clustered

![LightPhaseDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503592-d547d657-10f3-4511-8f00-739442876bc9.png)

#### Render Color Duration

* All Pipelines

![RenderColorDurationBarAll](https://user-images.githubusercontent.com/27753696/182503770-e7b2441e-fd8a-4e5d-937c-d2551c6d2f7f.png)

* Deferred

![RenderColorDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182503775-e4dfae38-8732-42ff-a8ab-6341ec0f87e3.png)

* Deferred without Default

![RenderColorDurationBarDeferredNoDefault](https://user-images.githubusercontent.com/27753696/182503777-ad3d8714-52fb-43ba-a475-0c904818d373.png)

* Forward

![RenderColorDurationBarForward](https://user-images.githubusercontent.com/27753696/182503778-a42ee7fc-6787-42a7-b56d-5c31768587cc.png)

* Forward without Default

![RenderColorDurationBarForwardNoDefault](https://user-images.githubusercontent.com/27753696/182503784-f34b49ba-e0a8-4dc3-9298-ebf7cd447a55.png)

* Tiled

![RenderColorDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503785-362d4294-cef3-441c-a1ea-1ed317b52474.png)

* Tiled without Shading

![RenderColorDurationBarTiledNoShading](https://user-images.githubusercontent.com/27753696/182503787-46c2f49a-c2b4-4f6c-9047-973b1adcacaf.png)

* Clustered
![RenderColorDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503773-7bb69780-ea92-4eda-ab15-10e9237b0a8a.png)

#### Tile / Cluster Assignment Duration

* All Pipelines

![TileClusterAssignmentDurationBarAll](https://user-images.githubusercontent.com/27753696/182503913-d4a12922-fa92-4a96-b72e-b155cc977650.png)

* Deferred

![TileClusterAssignmentDurationBarDeferred](https://user-images.githubusercontent.com/27753696/182503918-a2908607-fd21-444c-87a0-e2b331959dbe.png)

* Deferred without Shading

![TileClusterAssignmentDurationBarDeferredNoShading](https://user-images.githubusercontent.com/27753696/182503919-2491036f-62ef-44eb-93b4-80b2596a00c9.png)

* Forward

![TileClusterAssignmentDurationBarForward](https://user-images.githubusercontent.com/27753696/182503922-20d72f03-afe4-440f-a3ba-ed8e91946486.png)

* Tiled

![TileClusterAssignmentDurationBarTiled](https://user-images.githubusercontent.com/27753696/182503924-c2e8cb38-052c-4eeb-9bd1-2b265c9496a1.png)

* Clustered

![TileClusterAssignmentDurationBarClustered](https://user-images.githubusercontent.com/27753696/182503916-5dda0805-a25f-428b-8509-2bf4430e797f.png)

## 08.03

### Bandwidth Comparison

#### Frame

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Frame</th>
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
            <td>16.333333</td>
            <td>1</td>
            <td>17.333333</td>
            <td>17.666667</td>
            <td>53.666667</td>
            <td>13.666667</td>
        </tr>
        <tr>
            <td>Forward+</td>
            <td>35.333333</td>
            <td>2</td>
            <td>37.333333</td>
            <td>37.333333</td>
            <td>24.333333</td>
            <td>26.666667</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>35.666667</td>
            <td>2</td>
            <td>37.666667</td>
            <td>37.666667</td>
            <td>24.666667</td>
            <td>26.666667</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>38.666667</td>
            <td>2</td>
            <td>40.666667</td>
            <td>41</td>
            <td>18.666667</td>
            <td>29</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>34</td>
            <td>2</td>
            <td>36</td>
            <td>36.333333</td>
            <td>23.333333</td>
            <td>26</td>
        </tr>
        <tr>
            <td>Deferred</td>
            <td>20</td>
            <td>1</td>
            <td>21</td>
            <td>21</td>
            <td>53</td>
            <td>17</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>37</td>
            <td>2</td>
            <td>39</td>
            <td>39</td>
            <td>21</td>
            <td>28</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>36.333333</td>
            <td>2</td>
            <td>38.333333</td>
            <td>39.333333</td>
            <td>20.333333</td>
            <td>27.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>39</td>
            <td>2</td>
            <td>41</td>
            <td>41.666667</td>
            <td>15.666667</td>
            <td>29.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>36.666667</td>
            <td>2</td>
            <td>38.666667</td>
            <td>39</td>
            <td>21</td>
            <td>27.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>36.333333</td>
            <td>2</td>
            <td>38.333333</td>
            <td>39.333333</td>
            <td>21.333333</td>
            <td>27.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>39.666667</td>
            <td>2</td>
            <td>41.666667</td>
            <td>42</td>
            <td>16</td>
            <td>29.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>36.666667</td>
            <td>2</td>
            <td>38.666667</td>
            <td>39.333333</td>
            <td>21.333333</td>
            <td>27.666667</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>36</td>
            <td>2</td>
            <td>38</td>
            <td>38.666667</td>
            <td>20.666667</td>
            <td>28</td>
        </tr>
    </tbody>
</table>

#### Geometry Phase

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Geometry Phase</th>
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
            <td>Deferred</td>
            <td>19.666667</td>
            <td>21.333333</td>
            <td>41</td>
            <td>41.333333</td>
            <td>59.666667</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>19.666667</td>
            <td>21.666667</td>
            <td>41.333333</td>
            <td>42</td>
            <td>60.333333</td>
            <td>43</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>19</td>
            <td>21.666667</td>
            <td>40.666667</td>
            <td>41</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>18.333333</td>
            <td>21</td>
            <td>39.333333</td>
            <td>39.333333</td>
            <td>58.666667</td>
            <td>41.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>18.666667</td>
            <td>21.666667</td>
            <td>40.333333</td>
            <td>41</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>19</td>
            <td>21.666667</td>
            <td>40.666667</td>
            <td>41.333333</td>
            <td>60.333333</td>
            <td>42.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>18.666667</td>
            <td>21.666667</td>
            <td>40.333333</td>
            <td>41</td>
            <td>60.666667</td>
            <td>43</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>18</td>
            <td>21</td>
            <td>39</td>
            <td>39.666667</td>
            <td>58.666667</td>
            <td>41.666667</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>18</td>
            <td>21</td>
            <td>39</td>
            <td>39.666667</td>
            <td>58.666667</td>
            <td>41.666667</td>
        </tr>
    </tbody>
</table>

#### Light Phase

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Lighting Phase</th>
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
            <td>Deferred</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>85</td>
            <td>3.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>3</td>
            <td>0</td>
            <td>3</td>
            <td>4</td>
            <td>94.666667</td>
            <td>4.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>3.333333</td>
            <td>0</td>
            <td>3.333333</td>
            <td>4</td>
            <td>94.333333</td>
            <td>4.666667</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>94.666667</td>
            <td>5.333333</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>95.666667</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>2.333333</td>
            <td>0</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>94.333333</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>93.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>97</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>3</td>
            <td>0</td>
            <td>3</td>
            <td>4</td>
            <td>97</td>
            <td>5</td>
        </tr>
    </tbody>
</table>

#### Render Color

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Render Color</th>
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
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>0.666667</td>
            <td>82.666667</td>
            <td>3.333333</td>
        </tr>
        <tr>
            <td>Forward+</td>
            <td>2</td>
            <td>1</td>
            <td>3</td>
            <td>3.666667</td>
            <td>89.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>2.333333</td>
            <td>1</td>
            <td>3.333333</td>
            <td>4</td>
            <td>92.666667</td>
            <td>5.333333</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>3</td>
            <td>2</td>
            <td>5</td>
            <td>5</td>
            <td>91</td>
            <td>7</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>2.666667</td>
            <td>1</td>
            <td>3.666667</td>
            <td>4.666667</td>
            <td>92.666667</td>
            <td>6.333333</td>
        </tr>
    </tbody>
</table>

#### Tile / Cluster Assignment

<table>
    <thead>
        <tr>
            <th rowspan="3">Pipeline</th>
            <th colspan="6">Tile / Cluster Assignment</th>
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
            <td>Forward+</td>
            <td>1.333333</td>
            <td>1</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>23.333333</td>
            <td>12</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D Culling</td>
            <td>1.333333</td>
            <td>1</td>
            <td>2.333333</td>
            <td>2.666667</td>
            <td>26</td>
            <td>11</td>
        </tr>
        <tr>
            <td>Forward+ 2.5D, AABB-based Culling</td>
            <td>3.666667</td>
            <td>2</td>
            <td>5.666667</td>
            <td>5.666667</td>
            <td>41.666667</td>
            <td>14</td>
        </tr>
        <tr>
            <td>Forward Clustered</td>
            <td>0</td>
            <td>4</td>
            <td>4</td>
            <td>5</td>
            <td>43</td>
            <td>18</td>
        </tr>
        <tr>
            <td>Deferred Tiled</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>2</td>
            <td>24</td>
            <td>12</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D Culling</td>
            <td>0</td>
            <td>1</td>
            <td>1</td>
            <td>2</td>
            <td>26</td>
            <td>11</td>
        </tr>
        <tr>
            <td>Deferred Tiled 2.5D, AABB-based Culling</td>
            <td>1</td>
            <td>2</td>
            <td>3</td>
            <td>3</td>
            <td>43</td>
            <td>14</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>95.666667</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D Culling</td>
            <td>2.333333</td>
            <td>0</td>
            <td>2.333333</td>
            <td>3.333333</td>
            <td>94.333333</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Tiled (DICE) 2.5D, AABB-based Culling</td>
            <td>4</td>
            <td>1</td>
            <td>5</td>
            <td>5</td>
            <td>93.333333</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Deferred Tiled (Intel)</td>
            <td>2</td>
            <td>0</td>
            <td>2</td>
            <td>3</td>
            <td>97</td>
            <td>4</td>
        </tr>
        <tr>
            <td>Deferred Clustered</td>
            <td>0.333333</td>
            <td>4</td>
            <td>4.333333</td>
            <td>5</td>
            <td>42.333333</td>
            <td>18</td>
        </tr>
    </tbody>
</table>

### Thin GBuffer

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
<td>DS</td>
<td colspan="3" style="background-color:rgba(127, 127, 127, 0.5); color:white">Depth D24</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Stencil S8</td>
</tr>
<td>RT 0</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Light Accumulation.R R11</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Light Accumulation.R G11</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Light Accumulation.R B10</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white"></td>
</tr>
<tr>
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">WS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">WS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Z Sign B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
<tr>
<td>RT 2</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Diffuse Albedo.R R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Diffuse Albedo.G G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Diffuse Albedo.B B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Spec Intensity A8</td>
</tr>
</tbody>
</table>

### Normal without Encoding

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
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">WS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">WS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">WS Normal.Z B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

* Forward Clustered without Normal Encoding

![FCNoEncoding](https://user-images.githubusercontent.com/27753696/182577524-ea12eac9-99c9-491e-950b-3650eb189b1f.gif)

* Deferred Clustered without Normal Encoding

![DCNoEncoding](https://user-images.githubusercontent.com/27753696/182577533-faa1358f-8ca2-436d-866a-6a3768e1c073.gif)

### Baseline Normal Encoding

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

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
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Encoded Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Encoded Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Encoded Normal.Z B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 n)
{
    return half4(n.xyz * 0.5 + 0.5, 0.0);
}
```

```c
half3 BaseDecode(half4 enc)
{
    return enc.xyz * 2.0 - 1.0;
}
```

#### Result

* Forward Clustered Baseline Normal Encoding

![FCBaseline](https://user-images.githubusercontent.com/27753696/182750296-936227a4-3c96-484d-934a-2bb80874ef87.gif)

* Deferred Clustered Baseline Normal Encoding

![DCBaseline](https://user-images.githubusercontent.com/27753696/182750285-528aeedc-15dd-4240-a4d1-148dc25d6728.gif)

#### Normals

* Forward Clustered Baseline Normal Encoding

![FCBaselineNormal](https://user-images.githubusercontent.com/27753696/182750305-2a34e79d-9f5f-4f55-bec4-3c597a7b3054.gif)

* Deferred Clustered Baseline Normal Encoding

![DCBaselineNormal](https://user-images.githubusercontent.com/27753696/182750292-85cb0175-c6ed-48d4-8b43-42652ce5f265.gif)


### View Space Normal X Y, Z Reconstruction

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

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
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">VS Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">VS Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 vsNormal)
{
    return half4(vsNormal.xy * 0.5 + 0.5, 0.0, 0.0);
}
```

```c
half3 BaseDecode(half2 enc, float4x4 invViewMatrix)
{
    half3 wsNormal;
    wsNormal.xy = enc * 2.0 - 1.0;
    wsNormal.z = sqrt(1.0 - dot(wsNormal.xy, wsNormal.xy));
    wsNormal = mul(invViewMatrix, float4(wsNormal, 0.0)).xyz;
    return wsNormal;
}
```

#### Result

* Forward Clustered View Space Normal Z Reconstruction Encoding

![FCViewSpaceZReconstruction](https://user-images.githubusercontent.com/27753696/182748922-3ffded1c-6703-45ad-9e63-a6cb93b7786e.gif)

* Deferred Clustered View Space Normal Z Reconstruction Encoding

![DCViewSpaceZReconstruction](https://user-images.githubusercontent.com/27753696/182748906-98709b69-d6fa-4ed2-a857-b7c1593828ec.gif)

#### Normals

* Forward Clustered View Space Normal Z Reconstruction Encoding

![FCViewSpaceZReconstructionNormal](https://user-images.githubusercontent.com/27753696/182748963-56066e98-fe80-4e12-bd99-4b240ff1a3cc.gif)

* Deferred Clustered View Space Normal Z Reconstruction Encoding

![DCViewSpaceZReconstructionNormal](https://user-images.githubusercontent.com/27753696/182748913-fe09de27-5cd0-4730-91ee-1ac7f2ed3447.gif)

### Spherical Coordinates

[Source](https://aras-p.info/texts/CompactNormalStorage.html)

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
<td>RT 1</td>
<td style="background-color:rgba(255, 0, 0, 0.5); color:white">Encoded Normal.X R8</td>
<td style="background-color:rgba(0, 255, 0, 0.5); color:white">Encoded Normal.Y G8</td>
<td style="background-color:rgba(0, 0, 255, 0.5); color:white">Encoded Normal.Z B8</td>
<td style="background-color:rgba(255, 255, 255, 0.5); color:white">Glossiness A8</td>
</tr>
</tbody>
</table>

Encoding:

```c
half4 BaseEncode(half3 n)
{
    return half4((half2(atan2(n.y, n.x) / PI_F, n.z) + 1.0) * 0.5, 0.0, 0.0);
}
```

```c
half3 BaseDecode(half2 enc)
{
    half2 ang = enc * 2.0 - 1.0;
    half2 scth;
    sincos(ang.x * PI_F, scth.x, scth.y);
    half2 scphi = half2(sqrt(1.0 - ang.y * ang.y), ang.y);
    return half3(scth.y * scphi.x, scth.x * scphi.x, scphi.y);
}
```

#### Result

* Forward Clustered Spherical Coordinates Normal Encoding

![FCSphericalCoordinates](https://user-images.githubusercontent.com/27753696/182747941-4c284fc2-c026-4736-8788-7268c324abd2.gif)

* Deferred Clustered Spherical Coordinates Normal Encoding

![DCSphericalCoordinates](https://user-images.githubusercontent.com/27753696/182747922-a7f7b27a-b1d3-4dbf-928a-5b146e8f7047.gif)

#### Normals

* Forward Clustered Spherical Coordinates Normal Encoding

![FCSphericalCoordinatesNormal](https://user-images.githubusercontent.com/27753696/182747947-b7e719a4-2463-44fd-beef-c5ba8a6da2f7.gif)

* Deferred Clustered Spherical Coordinates Normal Encoding

![DCSphericalCoordinatesNormal](https://user-images.githubusercontent.com/27753696/182747949-fd67eaa5-b66e-4620-9847-6105cf951f26.gif)


