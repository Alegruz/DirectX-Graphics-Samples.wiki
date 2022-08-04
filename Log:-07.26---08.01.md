# 07.26

* Original flickering issue
  * Occurs when pixel shader in full-screen lighting phase fails to sample the lights.
  * Probable reason: Shadow map's depth and the coordinates doesn't match properly
* AABB based culling
  * Based on [an article](https://wickedengine.net/2018/01/10/optimizing-tile-based-light-culling/) regarding tile-based culling, Tiled shading now uses AABB based culling rather than frustum culling

# 07.27

## Performance Comparison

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

# 07.28

## Light Scalability Comparison

### Without Shadowing Cone Light

![LightScalability](https://user-images.githubusercontent.com/27753696/181684418-cc5d7c17-2451-492d-b644-78efcbb1f87a.png)

![LightScalabilityTiled](https://user-images.githubusercontent.com/27753696/181684423-32c03f48-0f60-4b76-8087-d622ea351c71.png)

![LightScalabilityTiledCulled](https://user-images.githubusercontent.com/27753696/181684425-3a68b85b-ed0f-4961-bdea-daeeaa9bcd2d.png)

![LightScalabilityClustered](https://user-images.githubusercontent.com/27753696/181684420-d2a2ca4d-b10c-4b9c-9f27-0bdfcbc55d44.png)

### With Shadowing Cone Light

![LightScalabilityShadow](https://user-images.githubusercontent.com/27753696/181684422-de2b0da2-92d0-480a-ac6f-bcdcc0aa2c99.png)

![LightScalabilityTiledShadow](https://user-images.githubusercontent.com/27753696/181684413-79b24dc3-84d5-4766-9000-48106a0c9830.png)

![LightScalabilityTiledCulledShadow](https://user-images.githubusercontent.com/27753696/181684426-95cdc265-70d0-4d83-902f-10f13194705a.png)

![LightScalabilityClusteredShadow](https://user-images.githubusercontent.com/27753696/181684421-32ac5f0f-7118-4c7f-ad3b-4f38baec565b.png)

# 07.29

* 2.5D Culling was not working properly
    * Z boundary issue fixed.

# 08.01

* Fixing clustered shading