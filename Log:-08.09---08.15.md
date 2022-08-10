# 08.09

* Fixing nan issues in deferred thin-gbuffer shading pipeline

# 08.10

* Fixed nan issues using stencils

## Profiling

### Deferred Pipelines

* All Deferred Pipelines (without the first few frames)

![DeferredSceneRenderDurations](https://user-images.githubusercontent.com/27753696/183858161-a35a690e-ca15-4b40-b56f-f36a452a3abc.png)

![DeferredOpaqueDurations](https://user-images.githubusercontent.com/27753696/183859865-196181f9-ff08-4516-8e8d-4db8e60d58e9.png)

![DeferredGeometryPhaseDurations](https://user-images.githubusercontent.com/27753696/183859592-670cec09-919f-4625-9d89-ed182bc5b59f.png)

![DeferredLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183859630-03685cd4-dd76-4e19-8778-ced40fafdc86.png)

* Optimized & Clustered Pipelines (without the first few frames)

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

