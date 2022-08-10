# 08.09

* Fixing nan issues in deferred thin-gbuffer shading pipeline

# 08.10

* Fixed nan issues using stencils

## Profiling

### Deferred Pipelines

* All Deferred Pipelines (without the first few frames)

![DeferredSceneRenderDurations](https://user-images.githubusercontent.com/27753696/183858161-a35a690e-ca15-4b40-b56f-f36a452a3abc.png)


* Optimized & Clustered Pipelines (without the first few frames)

![DeferredSceneRenderOptimizedDurations](https://user-images.githubusercontent.com/27753696/183858174-ed89714a-808f-4a16-8139-19b0b3bd6ebe.png)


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

