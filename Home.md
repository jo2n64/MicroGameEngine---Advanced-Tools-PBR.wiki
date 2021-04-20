# PBR FPS comparison test
![pbr](https://user-images.githubusercontent.com/22914312/115388666-6e47ac00-a1dc-11eb-9db8-7a369379be5c.png)
## Introduction
blablabla explanation bla 

**Evaluation Proposal**: Implement PBR within the Micro Game Engine and compare FPS by changing scene setup.

**Relevance**: PBR is relevant blablabla

mention that no other rendering techniques were made than the default culling thing

## PBRTexture and PBRColor comparison
![texturevscolor](https://user-images.githubusercontent.com/22914312/115388892-ba92ec00-a1dc-11eb-8e14-3d0b8b042075.png)
### Analysis

## Light count comparison
![lightcountavg](https://user-images.githubusercontent.com/22914312/115388899-be267300-a1dc-11eb-9685-01701cfc3aaa.png)
### Analysis
The chart now shows that there is a huge drop in FPS, due to having more lights, as well as having a lot of objects on screen. This can be attributed to the calculations made in the fragment shader (mention the names). Therefore, in a project setup like this one, it is best to keep the mesh and light count as small as possible, or to implement culling techniques to improve frame rate.