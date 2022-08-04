Welcome to the DirectX-Graphics-Samples wiki!

# Introduction

This project is a forked version of Microsoft's DirectX 12-based minimal renderer, MiniEngine.

This project adds Deferred Shading, Compute-based Tiled Shading, 2.5D Culling, AABB-based Culling, Clustered Shading, Normal Encoding into the MiniEngine.

This project is conducted as an assignment of all Engine Developer Interns of Pearl Abyss' Summer Internship Program.

The subject of this project is to show the historical advances of rendering pipeline with special interest on rendering many lights.

Final goal is to compare various techniques and argue which technique fits the most in AAA games of 2022, especially on open-world RPG genre.

# Log

## 07.11

Implemented simple GBuffer Pre Light Pass

Due to space transformation issues, implementing light pass is currently not working
