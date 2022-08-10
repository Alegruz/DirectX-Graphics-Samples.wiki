# 08.09

* Fixing nan issues in deferred thin-gbuffer shading pipeline

# 08.10

* Fixed nan issues using stencils

## Profiling

### Deferred Pipelines

* All Deferred Pipelines (without the first few frames for the scene render graph)

![DeferredSceneRenderDurations](https://user-images.githubusercontent.com/27753696/183858161-a35a690e-ca15-4b40-b56f-f36a452a3abc.png)

![DeferredOpaqueDurations](https://user-images.githubusercontent.com/27753696/183859865-196181f9-ff08-4516-8e8d-4db8e60d58e9.png)

![DeferredGeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183859592-670cec09-919f-4625-9d89-ed182bc5b59f.png)

![DeferredLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183859630-03685cd4-dd76-4e19-8778-ced40fafdc86.png)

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

![ThinGBufferOpaqueDurations](https://user-images.githubusercontent.com/27753696/183866436-276da056-fd49-44aa-95bb-a85ce51228e9.png)

![ThinGBufferGeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183866503-0c280024-7c35-4286-8392-8be31408357e.png)

![ThinGBufferLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183866478-867e3481-e0f7-4085-bb32-6a3b1a2e1730.png)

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


