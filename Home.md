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
with PBRColor and PBRTexture being applied (depending on the test done). The PBR was implemented within the Micro Game Engine, an engine made to practice OpenGL, by following the tutorial on the LearnOpenGL website, content provided by Joey de Vries ([link here](https://learnopengl.com/PBR/Theory)).



**Evaluation Proposal**: Implement PBR within the Micro Game Engine and compare FPS by changing scene setup.

**Relevance**: PBR finds use in a lot of media today, especially video games and movie making. Today, most mid to high-end hardware are capable
to produce and render PBR content, and it is also implemented in several game engines such as Unity, Unreal, CryEngine, Godot etc.

Another use found is in image decomposition, where it helps to more accurately portray real-life lighting. (Li, Z., & Snavely, N. (2018).)

**References:**

* Li, Z., & Snavely, N. (2018). CGIntrinsics: Better Intrinsic Image Decomposition Through Physically-Based Rendering. Lecture Notes in Computer Science (Including Subseries Lecture Notes in Artificial Intelligence and Lecture Notes in Bioinformatics), 11207 LNCS, 381–399. https://doi.org/10.1007/978-3-030-01219-9_23


## PBRTexture and PBRColor comparison
For this test, I swapped between using a PBRTexture material and a PBRColor material, as well as changing the amount of objects on screen, to determine which material is more efficient to use.


![texturevscolor](https://user-images.githubusercontent.com/22914312/115550329-02337980-a2aa-11eb-8a62-d3556ad3a79a.png)
### Analysis
The chart shows that for most of the cases, both PBRTexture and PBRColor share relatively the same framerate. The biggest difference by far would be when rendering 400 Stanford Dragons - because of the additional information needed for PBRTexture (albedo, normal, roughness, and metallic map), as well as the polygon count difference (100,000 triangles, compared to 968 for Suzanne, and mere 12 for the cube), are the main reasons why the framerate goes so low.


## Light count comparison
For this test, I simply changed the amount of lights to see how it would impact the framerate, expecting that the more lights there are, the more the FPS will drop.

![lightcountavg](https://user-images.githubusercontent.com/22914312/115550336-0495d380-a2aa-11eb-8e33-34ab52f6a010.png)
### Analysis
This chart clearly shows the influence of the number of lights in the scene. While the hardware has no struggles rendering 200 meshes, due to the number of iterations made during fragment calculation (O(numberOfLights)), and like the previous chart, the polygon count, leads to a significant drop in the framerate. In conclusion, two major factors to keep in mind are to optimize the light usage (if we don't need an abundant amount of light), and polygon count (low-poly meshes, or changing LOD depending on the object's position from the camera)

![400dragons](https://user-images.githubusercontent.com/22914312/115551205-07dd8f00-a2ab-11eb-85bb-582526fad48e.png)
> 400 dragons in a scene. Pretty sure that's over redundant.


***

*Microfacet model - the theory that claims that any surface has very small reflective particles (microfacets) whose order depends on the roughness of the surface

*BRDF(Bidirectional Reflectance Distribution Function) - a function that calculates the reflectiveness of light on an opague surface. Also used for Blinn-Phong model of lighting
