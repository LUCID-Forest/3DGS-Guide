--- 
title: "3DGS Guide"
author: "Averyl Shifflett"
date: "2026-12-17"
site: bookdown::bookdown_site
---

# Background Information {-}

## What is Gaussian Splatting?   {-}
3D Gaussian Splatting (or 3DGS) is a type of [radiance field representation](https://radiancefields.com/what-is-gaussian-splatting) that explicitly renders a scene using small ellipsoids called Gaussians. Each Gaussian has a specific position, size and orientation, as well as associated colour and transparency. This allows the scene to render in real-time as a user navigates throughout the Gaussians overlapping in 3D space and to account for changes in viewing angle using spherical harmonics and lots of math.

 
## How does it work? {-}
3DGS scenes can be made from either still images from different angles, frames extracted from videos, or a combination of both!  
1. **Structure-from-Motion** algorithm uses parallax and viewing angles to determine camera locations and create a sparse point cloud from input images   
2. **Gaussian initialization**: uses the sparse point cloud as seed points for initial Gaussians   
3. **Optimization process** : iteratively refines the Gaussians by comparing each render to the initial images

If you're interested in learning more, you can find the original paper and repository [here](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/)! For now, all you need to understand is that a scene is made up of overlapping little shapes.

## History {-}

## Applications {-}

## Examples {-}
#### Caving {-}
November 29, 2026 -  White Balcony near Port Renfrew BC
[Middle Balcony](https://superspl.at/scene/0e38bdf4)  
[Upper Balcony](https://superspl.at/scene/4e0f2ee2)  
[Both Balconies](https://www.markdownguide.org)  
[Main Entrance](https://superspl.at/scene/1018581c)  
[Waiting Room](https://superspl.at/scene/d0483836)



<!--chapter:end:index.Rmd-->

# Tutorial (for use in the D4S Lab)

Here we will walk through an example of a workflow for use in the D4S lab with available equipment and downloaded software programs.  

**D4S Lab** [**Example Splat**](https://superspl.at/scene/2659563f)  {-}
*Skip to the Examples at the end of this section to see more splats!*

## Image Capture 
### Camera: Insta360 X5 {-}  

![Insta3560 X5 camera](https://github.com/averylshifflett/3dgs-guide/blob/main/images/insta360x5camera.jpg?raw=true)

Provides the following [file formats](https://www.youtube.com/watch?v=l8552YkL0HE&t=144s):  

##### Images: {-}  
- **INSP:** Insta360 Original Photo format  
- **DNG:** Digital Negative - large unprocessed RAW photos  

##### Videos: {-}  
- **INSV:** Insta360 Original Video format 
- **LRV:** Low-Resolution Video - small preview video files  

You can open, view, and edit all these files using the [Insta360 Studio app](https://www.insta360.com/download/app/studio2019) but you don't need to do any pre-processing before you use them in the 3DGS process!

### Capture Parameters
The best settings will depend on what you are trying to capture, but in general use:  
  
**PureVideo mode at 8k and 30fps**  
*Note: this will automatically enhance your images in low light conditions but will also affect any text you have in view of the shot*   

Always shoot with the highest practical resolution and lock the exposure to keep the lighting as consistent as possible  

Attach the camera to a telescoping pole/ selfie stick and move consistently throughout the space. Try not to make any sharp turns since the parallax from the capture path is needed to create the dataset

##### Types of scenes  {-}  
- Bounded Scenes: inside
- Unbounded Scenes: outside  
-- Avoid changes in light (like going from direct sun to shadow)  
-- Capture past the intended boundary of your scene 
- People   
-- Keep videos short as subjects will need to stay as still as possible!  
-- It's impossible to avoid all uncanny valley effects, but make sure to get a close up shot of each face as you're capturing

Some more tips here with this [Insta360 Shooting Guide](https://www.freegaussian.ai/blog/insta360-to-gaussian-splat)

## Image Processing 
### *Spirula Studio* {-}
Spirula Studio is a free open-source 3D Gaussian Splatting pipeline that lets you edit and process videos, create datasets, and train models all together. 

Upload your 360 videos to automatically extract frames from the video and estimate camera locations using a Structure-from-Motion algorithm to create an initial sparse point cloud used as start point to create Gaussians.

### Launch Spirula Studio and Create a New Dataset  
![Spirula launch page](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_CreateDataset.png?raw=true)  
From the Spirula Studio launch page you can open already created datasets, open models or reconstructions, see your activity history and more.

### Add your Camera Files    
![Add Camera Files](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_AddVideos.png?raw=true)   
You can upload multiple photos/ videos at a time, upload an already created dataset, and can even add LiDAR data!
  
### Trim the Video  
![Video Editing](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_VideoTrim.png?raw=true)  

The video might take a while to load and finish decodingd, but once it does you're able to play the video and trim it using the green and red sliders along the bottom to cut out frames from the beginning and end of the video where you're touching the camera record button or adjusting the selfie stick.  
If you have multiple videos/images you can click between them on the left and trim them individually.

### Set your Output Folder directory
![Set Output Folder](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_SetOutputLocation.png?raw=true)  
Once you've trimmed the input videos, you can make other changes but extracting 2 frames per second is a good default setting. Below your input files, you can click on the Browse button to set an output directory for the created dataset.

### Set the Preset to 360-camera default settings
![Set Preset](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_ChangePreset.png?raw=true)  
Once you've set up the rest of your settings you can come back here to save a new preset if you've made changes and want to remember what settings you used.

### Edit the Settings
![Edit Settings](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_Settings.png?raw=true)   
Click the two highlighted boxes and keep the default levels.  
*Adapt the rate to motion* will allow Spirula to select more frames per second (higher than the default of 2 fps we set above) when the camera is moving faster.  
*Skip blurry frames* sets a blur threshold used when extracting frames. The quality of the reconstruction will depend on the resolution and clarity of the frames used.

### Turn on Masking
![Edit Settings](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_Masking.png?raw=true) 
Click the box to *Hide masked areas from the reconstruction too* .  Use the drop down menus to select a Model and text detector. If this is your first time you'll need to wait while each model downloads.  
This allows a computer vision SAM (Segment Anything Model) to analyse frames and mask out unwanted objects from each frame responding to your prompts.

Click to *Try the mask...*

![Try the Mask](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_TryTheMask2.png?raw=true)  

A pop-up will open and allow you to edit the mask. Using the slider at the bottom you can move between frames from each half of the camera and click the *Try it* button to open the preview.  

Everything highlighted in red on the preview frame will be removed from the reconstruction.

![Try the Mask](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_TryTheMask1.png?raw=true)   

The mask will come pre-loaded with suggested text prompts that you can edit, or click the arrow to select from more *Common Subjects*.  

If there's something else you want masked out that isn't working from a text prompt you can click on specific objects in the preview.  

Make sure you've clicked the box to *Cut away the fisheye border* and adjust the slider to a level that looks good in the preview.  

### Optional Depth estimation and Dense point cloud

![Depth estimation and Dense resconstruction](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_DepthAndDense.png?raw=true)     
Click the box to *Estimate depth and normals* and use the drop-down menu to select a Geometry model.  
Click the box to *Enable dense reconstruction*  
These are both optional and will add more processing time, but if you are using a machine with enough GPU and have the processing time they are useful to include.

![Depth example](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_DepthAndNormals.png?raw=true)  
This is an example of the depth map created for one frame.

### Set training to start after creating the dataset
![Start training](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_Training.png?raw=true)  
Click the box to *Start training after dataset creation*. and make sure to use the drop-down menu to select the 360-camera preset.   If you leave the boxes blank, they will default to 1 million max splats, an SH degree of 3, and 30 000 training steps.

This will allow the process to start automatically and save time if you leave it running overnight!  

### Create the dataset!
![Create Dataset button](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_CreateDatasetButton.png?raw=true)  
Now you're ready to hit *Create dataset*. This will take a while. You can follow along with the progress, or leave it running and come back once it's finished!

#### Here's how to watch the run {-}
![Show the Run](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_Features.png?raw=true)
Along the top of the main window, the current step of the run will be highlighted in green. If you click the box to *Show what the run is doing*, you can see the outputs from the frame selection, results of the masks, identified features (shown here), etc...

![Match Map](https://github.com/averylshifflett/3dgs-guide/blob/main/images/Spirula_MatchMap.png?raw=true)  
The match map shows identified features that are matched between different frames.


When the run is finished there will be a message in the text window at the bottom and you can look at the outputs!

## Splat Processing  

### *SuperSplat* {-}
SuperSplatallows you to edit and host your splat with a shareable URL.
 
### Open Splat in Editor   
![Open Editor](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_Editor.png?raw=true)   
Open the [SuperSplat editor](https://superspl.at/editor)  

![Upload PLY](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_PLYlocation.png?raw=true)   
Navigate to your PLY file following the path above from your output dataset folder and drag it into the editor.

### How to navigate

### Orient the scene
![Orient](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_Orient.png?raw=true) Click on the *Orient* button along the bottom toolbar. Click to place two points tracing a vertical (bottom then top). Make sure you look at your line from multiple angles and click on each vertex to adjust. Once the line is vertical click *Align to Grid* and then re-navigate your way back inside the scene. 

### Size the scene
![Measure](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_Measure.png?raw=true) Click on the *Measure* button along the bottom toolbar. Click to place two points and adjust the measurement if needed. Same as with orienting the scene, it's important to look at your line from multiple angles and click on each vertex to adjust.

### Clean up floaters
![Floater](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_Floater.png?raw=true)
Here's an example of a floater/ artifact left behind in the splat.  
Since there are so many tools to use, I recommend checking out this [video tutorial](https://www.youtube.com/watch?v=8qaLfwkkSdU) on ways to remove floaters from your splat.

### Save and Export File
![File Export](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_FileExport.png?raw=true)  
Under the *File* drop-down, select *Export* as a *PLY file*  
![Export](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_Export.png?raw=true)  
Choose your location (the same as the original PLY file) and rename it. Click to *Compress the PLY*. this will save file space and will speed up rendering time once you publish.

### Upload splat
![Upload Splat](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_UploadButton.png?raw=true)  
Make sure you're signed into SuperSplat (or make an account with PlayCanvas if you don't have one yet) and click the *Upload* button  

![Upload Splat](https://github.com/averylshifflett/3dgs-guide/blob/main/images/SS_UploadNewScene.png?raw=true)
 

<!--chapter:end:Tutorial.Rmd-->

# Resources {-}
[360Camera3DModelling_Story.docx](https://041gc.sharepoint.com/:w:/r/sites/msteams_9a43eb_900656/_layouts/15/Doc.aspx?sourcedoc=%7B219A7E2E-5AD3-4F04-B201-B0FE7EA50FA1%7D&file=360Camera3DModelling_Story.docx&action=default&mobileredirect=true&wdwpf=doclib-t) Last modified April 2025

[3D Gaussian Splatting](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/3d_gaussian_splatting_high.pdf)

[What is Gaussian Splatting?](https://radiancefields.com/what-is-gaussian-splatting)


[3D Capture Guide](https://medium.com/@Jamesroha/gaussian-splatting-a-complete-student-guide-to-3d-capture-in-2026-1195a6265870)

###Helpful Videos {-}

[Unlocking the Mystery of Sparse Point Clouds in Gaussian Splatting](https://www.youtube.com/watch?v=RoZg_-Npi0E) 

[How to Use 360 Video for 3D Gaussian Splatting (and NeRFs!)](https://www.youtube.com/watch?v=LQNBTvgljAw)  


[3DGS with an insta360 camera](https://www.freegaussian.ai/blog/insta360-to-gaussian-splat)  


[video](https://www.youtube.com/watch?v=kzsAnQX8f5w)  

[video](https://www.youtube.com/watch?v=nd084X0n7t4)  

[video](https://www.youtube.com/watch?v=ivLy5Hs-pfM)  

<!--chapter:end:Resources.Rmd-->

