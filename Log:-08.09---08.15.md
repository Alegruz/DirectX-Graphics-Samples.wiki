# 08.09

* Fixing nan issues in deferred thin-gbuffer shading pipeline

# 08.10

* Fixed nan issues using stencils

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

|Pipelines         |Additional Memory|
|------------------|-----------------|
|Forward           |0                |
|Forward+          |0                |
|Forward Clustered |0                |
|Deferred          |0                |
|Deferred Tiled    |0                |
|Deferred Clustered|0                |

#### 3. Memory footprint of all inputs

#### 4. Forward+ requires less memory traffic than compute-based deferred lighting

### Deferred Pipelines

#### 1. Lighting costs are independent of scene complexity

#### 2. Fewer draw calls

|Pipeline           |Opaque Draw Calls|
|-------------------|-----------------|
|Forward            |29               |
|Forward+           |29               |
|Forward+ 2.5D      |29               |
|Forward+ 2.5D AABB |29               |
|Forward Clustered  |29               |
|Deferred Clustered |30               |

#### 3. Bandwidth issue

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

#### 4. High fill-rate

* Reading lighting inputs from G-Buffer is an overhead

#### 5. Accessing lighting related textures might be less cache-coherent

### Thin G-Buffer

#### 1. Less bandwidth / memory than Deferred

### Tiled Shading

#### 1. Fastest

#### 2. Low bandwidth

#### 3. High performance

#### 4. Constant & minimal bandwidth

#### 5. Depth discontinuities

#### 6. Culling overhead for small light sources

#### 7. UAV writing might be slower than standard PS

#### 8. Frustum-primitive tests are either too coarse or too slow

### Clustered Shading

#### 1. Performance is typically the same or better than Tiled

#### 2. No depth discontinuities

# Reference

<a id="Pesce14" href="http://c0de517e.blogspot.com/2014/09/notes-on-real-time-renderers.html">Notes on Real-Time Renderers</a>. [Angelo Pesce](http://c0de517e.blogspot.com/), [Activision](https://www.activision.com/) / [Roblox](https://www.roblox.com/). [C0DE517E Blog](http://c0de517e.blogspot.com/).<br>
<a id="Olsson15" href="https://efficientshading.com/wp-content/uploads/s2015_introduction.pdf">Introduction to Real-Time Shading with Many Lights</a>. [Ola Olsson](https://efficientshading.com/), [Chalmers University of Technology](https://www.chalmers.se/en/Pages/default.aspx) / [Epic Games](https://www.epicgames.com/site/en-US/home). [SIGGRAPH 2015: Real-Time Many-Light Management and Shadows with Clustered Shading Course](http://s2015.siggraph.org/attendees/courses/sessions/real-time-many-light-management-and-shadows-clustered-shading.html).<br>