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