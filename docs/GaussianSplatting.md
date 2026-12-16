# 3DGS Guide
>https://averylshifflett.github.io/3dgs-guide/ 
>
> Averyl Shifflett  
> Last edit: 14 December, 2026

## Background
**D4S Lab** [**Example Splat**](https://superspl.at/scene/2659563f)  
*Skip to the Examples section at the end for more splats!*

**What is Gaussian Splatting?**   
3D Gaussian Splatting (or 3DGS) is a type of [radiance field representation][1] that explicitly renders a scene with small ellipsoids called Gaussians. Each Gaussian has a specific position, size and orientation, as well as an associated colour and transparency. This allows the Gaussians to overlap in 3D space and render in real-time as a user navigates throughout the scene. using spherical harmonics the Gaussians can accounting for shape, colour and light capture eevn as it changes with viewing angle through reflections of glass and water

  Rasterization process (to render every Gaussian projected onto 2D plane of camera, sorted and blended based on properties)



**How does it work?**  
3DGS scenes can be made from either still images, videos, or a combination of both!  
A Structure-from-Motion algorithm uses parallax and viewing angles to determine camera locations and create a sparse point cloud




Here we will walkthrough an example of a workflow for use in the D4S lab with available equipment and downloaded software programs.

## Camera: Insta360 X5
![Insta3560 X5 camera](https://github.com/averylshifflett/3dgs-guide/blob/main/images/insta360x5camera.jpg)
### Parameters 
The best settings will depend on what you are trying to capture, but in general the best setting will be to use:  
**PureVideo mode at 8k and 30fps**.   
*Note: this will automatically enhance your images in low light conditions but will also affect any text you have in view of the shot*

Attach the camera to a telescoping pole/ selfie stick and move consistently throughout the space. Try not to make any sharp turns since the parallax from the capture path is needed to create the dataset

[Insta360 Shooting Guide][2]



Always shoot with the highest practical resolution and lock the exposure to keep the lighting as consistent as possible

-          360 footage saved as equirectangular panorama (effective detail lower than camera’s pixel count

>Some more notes on choosing the best parameters:
>
> #### Bounded Scenes: inside
> Capture past intended boundary
>
> #### Unbounded Scenes: outside
> - Avoid changes in light (like going from direct sun to shadow)
>
> #### People 
> - Keep videos short as subjects will need to stay as still as possible 
> It's impossible to avoid all uncanny valley effects, but make sure to get a close up shot of each face as you're capturing


## Image Processing with Spirula Studio
Spirula Studio lets you edit and process all together to automatically extract frames from the video and estimate camera locations using a Structure-from-Motion algorithm to create an initial sparse point cloud used as start point to create Gaussians

### Dataset Creation

#### Masking

### Training





## SuperSplat


## Examples
#### Caving 
November 29, 2026 -  White Balcony near Port Renfrew BC

[Middle Balcony](https://superspl.at/scene/0e38bdf4)  
[Upper Balcony](https://superspl.at/scene/4e0f2ee2)  
[Both Balconies](https://www.markdownguide.org)  
[Main Entrance](https://superspl.at/scene/1018581c)  
[Waiting Room](https://superspl.at/scene/d0483836)

#### Swan Lake Site Yard


**3D Gaussian Splatting for Real-Time Radiance Field Rendering _Kerbl et al. 2023_**

-          3D Gaussians as a flexible and expressive scene representation

-          cameras calibrated with Structure-from-Motion (SfM)

-          initialize the set of 3D Gaussians with the sparse point cloud produced for free as part of the SfM process.


## Compare to

old surveying, triangle, angles

Then photogrammetry – good at shape and measurement

Structure AND lifelike appearance (2020 NeRF!!)

2022 Gaussian Splatting paper

Radiance field output (volumetric representation of how scene looks incl view-dependent effects) VS photogrammetry – produces mesh and texture (output is geometry, surface model)

## Applications:
Asset change and monitoring

-          Radiance fields in workflows

-          Historical reconstructions (if enough photos!)

-          Better understand -> better decisions

-          Help understand enviroment

-          City planning

-          Disaster planning and emergency response (time is essential!)

-          Research to industrial uses

-          Gaussian splat  = individual coloured points built from appearance

-          Virtual time machines (infrastructure installation later hidden at construction for example)

-          Artificial intelligence models that can understand scenes (LLM) Change detection, Hazard detection

-          Radiance Fields queriable environments soon (not just lifelike 3D representations!)

-          Scaleable

 Photogrammetry reconstruction issues with glass/ thin structures etc

o   Survey grade measurements

o   Reuse photogrammetry images

o   Splatting can be captured and shared by url

o   Communicate future plans

o   3D timelapse


## Resources
[360Camera3DModelling_Story.docx](https://041gc.sharepoint.com/:w:/r/sites/msteams_9a43eb_900656/_layouts/15/Doc.aspx?sourcedoc=%7B219A7E2E-5AD3-4F04-B201-B0FE7EA50FA1%7D&file=360Camera3DModelling_Story.docx&action=default&mobileredirect=true&wdwpf=doclib-t) Last modified April 2025

[1]: [https://radiancefields.com/what-is-gaussian-splatting](https://radiancefields.com/what-is-gaussian-splatting)
[2]: https://www.freegaussian.ai/blog/insta360-to-gaussian-splat
[3]: https://www.youtube.com/watch?v=ivLy5Hs-pfM 

Helpful Videos 



- [Unlocking the Mystery of Sparse Point Clouds in Gaussian Splatting](https://www.youtube.com/watch?v=RoZg_-Npi0E) (Olli Huttunen August 15, 2024) 

- [How to Use 360 Video for 3D Gaussian Splatting (and NeRFs!)](https://www.youtube.com/watch?v=LQNBTvgljAw) 

- 360 Capturing and Splitting 360 Videos   




[Pipeline][3] 


1.      Capture – same input from traditional photogrammetry can work! Photos from diff ANGLES OR VIDEOS

2.      Process with Structure-from-Motion (SfM) algorithm to estimate camera locations = SPARSE 3D point cloud

3.      Gaussian initialization - sparse points => seed positions for initial Gaussians

4.      Optimization – Gaussians refined by comparing renders of current cloud against OG photos

a.      Training signal = "make the rendered view look more like this real photo.”

5.      Output – Splat (.ply or .splat with millions of optimized 3D Gaussians)



[https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/3d_gaussian_splatting_high.pdf](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/3d_gaussian_splatting_high.pdf)


[https://www.freegaussian.ai/blog/insta360-to-gaussian-splat](https://www.freegaussian.ai/blog/insta360-to-gaussian-splat)


[https://www.youtube.com/watch?v=kzsAnQX8f5w](https://www.youtube.com/watch?v=kzsAnQX8f5w)

https://www.youtube.com/watch?v=nd084X0n7t4