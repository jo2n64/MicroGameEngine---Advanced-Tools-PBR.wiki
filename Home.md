# PBR FPS comparison test
![pbr](https://user-images.githubusercontent.com/22914312/115388666-6e47ac00-a1dc-11eb-9db8-7a369379be5c.png)
## Introduction
**Physically based rendering**, also known as **PBR**, is a collection of rendering techniques that produce a result which closely matches
the physical world. Therefore, it is also an approximation of reality (because the techniques are based around physics), so PBR needs to satisfy the following conditions:
* Be based on microfacet model*
* Be energy conserving
* Use a physically based BRDF*

Major factors that contribute to PBR's performance are the number of lights in a scene (more resources needed for processing), polygon count of
the meshes provided (more fragments to be calculated), and the number of meshes in the scene.

My scene setup consists of having a plane with an applied PBRColor material, rotating lights around the plane, and varying amounts of meshes
with PBRColor and PBRTexture being applied (depending on the test done). The PBR was implemented within the Micro Game Engine, an engine made to practiceOpenGL, by following the tutorial on the LearnOpenGL website, content provided by Joey de Vries ([link here](https://learnopengl.com/PBR/Theory)).



**Evaluation Proposal**: Implement PBR within the Micro Game Engine and compare FPS by changing scene setup.

**Relevance**: PBR finds use in a lot of media today, especially video games and movie making. Today, most mid to high-end hardware are capable
to produce and render PBR content, and it is also implemented in several game engines such as Unity, Unreal, CryEngine, Godot etc.

Another use found is in image decomposition, where it helps to more accurately portray real life lighting. (Li, Z., & Snavely, N. (2018).)

**References:**

* Li, Z., & Snavely, N. (2018). CGIntrinsics: Better Intrinsic Image Decomposition Through Physically-Based Rendering. Lecture Notes in Computer Science (Including Subseries Lecture Notes in Artificial Intelligence and Lecture Notes in Bioinformatics), 11207 LNCS, 381–399. https://doi.org/10.1007/978-3-030-01219-9_23


## PBRTexture and PBRColor comparison
![texturevscolor](https://user-images.githubusercontent.com/22914312/115550329-02337980-a2aa-11eb-8a62-d3556ad3a79a.png)
### Analysis
The chart shows that both PBRTexture and PBRColor both share relatively the same framerate. Some very minor differences can be noticed at some cases (400 suzannes and the Stanford Dragon) that the average FPS is slightly lower when using a texture. This is mainly because of the additional map information for each layer of the material (albedo, normal, metallic and roughness, where these values are manually set with variables for the PBRColor) in combination with the polygon count (

## Light count comparison
![lightcountavg](https://user-images.githubusercontent.com/22914312/115388899-be267300-a1dc-11eb-9685-01701cfc3aaa.png)
### Analysis
The chart now shows that there is a huge drop in FPS, due to having more lights, as well as having a lot of objects on screen. This can be attributed to the calculations made in the fragment shader (mention the names). Therefore, in a project setup like this one, it is best to keep the mesh and light count as small as possible, or to implement culling techniques to improve frame rate.

