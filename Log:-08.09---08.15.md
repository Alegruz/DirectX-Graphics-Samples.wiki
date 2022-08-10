# 08.09

* Fixing nan issues in deferred thin-gbuffer shading pipeline

# 08.10

* Fixed nan issues using stencils

## Profiling

### Deferred Pipelines

* All Deferred Pipelines

![DeferredDurations](https://user-images.githubusercontent.com/27753696/183844610-fce275c7-2f20-469e-a250-b755a3301aac.png)

![DeferredOpaqueDurations](https://user-images.githubusercontent.com/27753696/183846041-5de6036a-149b-4931-8e91-80aa3904cb3c.png)

![DeferredLightingPhaseDurations](https://user-images.githubusercontent.com/27753696/183847089-617db267-cc50-4926-89b7-ab23ea665fb5.png)

* Optimized & Clustered Pipelines (without the first few frames)

![DeferredOptimizedDurations](https://user-images.githubusercontent.com/27753696/183844686-277fd67f-623a-4a59-8ec9-5233f99baabc.png)

![DeferredOpaqueOptimizedDurations](https://user-images.githubusercontent.com/27753696/183846038-25fb4b90-5078-4547-b073-6317eedfa612.png)

![DeferredLightingPhaseOptimizedDurations](https://user-images.githubusercontent.com/27753696/183847108-3032544e-3005-4ca1-b24f-6694a9d7a831.png)

#### The Rest

![DeferredDefaultDurations](https://user-images.githubusercontent.com/27753696/183844550-7afeb85c-0a9c-4522-889f-2c685da945ea.png)

![DeferredT‎iledDurations](https://user-images.githubusercontent.com/27753696/183843235-16d0772b-2216-487e-ad1b-5250cb110199.png)

![DeferredT‎iled2_5dDurations](https://user-images.githubusercontent.com/27753696/183843248-9193fc73-5c1f-4a4a-9b1d-a67c6242837b.png)

![DeferredT‎iled2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183843258-37517813-edc1-4545-b5ad-d15b247006fd.png)

![DeferredTiledDiceDurations](https://user-images.githubusercontent.com/27753696/183843271-6b73b227-3446-49c3-8942-b3830c560d6e.png)

![DeferredT‎iledDice2_5dDurations](https://user-images.githubusercontent.com/27753696/183843286-921e37b8-5c8b-46ec-8b9b-87fa1659cbbd.png)

![DeferredT‎iledDice2_5dAabbDurations](https://user-images.githubusercontent.com/27753696/183843288-7301dab1-b99c-494f-903f-67f6f3c4b0fa.png)

![DeferredTiledIntelDurations](https://user-images.githubusercontent.com/27753696/183843307-3bcfb670-b13a-44cf-84ec-57c4620df7bb.png)

![DeferredClusteredDurations](https://user-images.githubusercontent.com/27753696/183843320-cd4bc153-8a2b-484b-ac7c-f6ec3632c901.png)

