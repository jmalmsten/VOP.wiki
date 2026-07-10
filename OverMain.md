# Overview of the GUI
This overview of the GUI is written with the VOP0.16.10 in mind. This software is in active development and it means that things can and will change before the wiki is updated.
## Header
![Screenshot of the header](graphics/gui/header.jpg 'Screenshot of the header')

This bit has the version number of the installed VOP. The pages buttons, the ADM toggle and the ONLINE/OFFLINE indicator

## Status
![Screenshot of the status section](graphics/gui/StatusSection.jpg 'Screenshot of the status section')
This bit is where you see what the VOP is doing right now. It'll show status bars, estimations of the job and links to workprints

## Mags
![Screenshot of the Mags section](graphics/gui/mags.jpg 'Screenshot of the mags section')
Here we have the bits that handles the Camera Magazine (CAM MAG) and the projection mags (PROJECTION MAG, PROJECTION BIPACK 1 and PROJECTION BIPACK 2)

### UPLOAD and NUKE

All four has the ability to upload stills and videos for use in jobs. You use the UPLOAD button on each for that. 

When you want to clear out whatever is in the mag, you can press its NUKE button. This is destructive and cannot be undone in the GUI. 

### Frame counter
Each of the mags have a segmented display styled frame counter that shows what is active at the moment. It has thee states. 

#### ----/----
This is indicating an empty mag. Nothing is uploaded.
#### ####/####
When there's numbers in this display. A video has been uploaded and ingested as a TIFF sequence. The left side shows which TIFF is loaded in the mag gate. The right side shows the runtime in number of frames. So a video of 149 frames where frame number 23 is active in the gate The display will show ```23/149```
#### SINGLE FR
When only a single still is uploaded to the mag, the display will show as ```SINGLE FR``` to differentiate from when a video is uploaded.

---

The following is only on the PROJECTION MAG, PROJECTION BIPACK 1 and PROJECTION BIPACK 2

### Eyeball
This is used to enable and disable that layer. It controls if the mag should be ignored by the renderer, and when it's disabled, its columns are also hidden while the eyeball is disabled.

### World Scale controls
In order to help out moving the images around in 3D. Each of the mags on the projector side have controls to set the world scale.

#### Ref Z
This sets how far away from the camera the image should be to fulfill the FIT FOV and FILL FOV buttons. Default is -1.0. You can change this if you want.

#### World Scale
This is a float setting how much the mags 3D world is scaled. This defaults to 1.0 and will be updated with the FIT FOV and FIlL FOV buttons.

#### FIT FOV
This buttons tells the VOP to scale the mags 3D world so that at the distance set at Ref Z, At X & Y coordinates at 0.0,0.0, and no rotation, the image should be just big enough to touch the edge of the virtual camera's frustum.

#### FILL FOV
Same as FIT FOV, only with this, it fills the cameras view at the same position and rotation.

## Preview Area
![Screenshot of the Preview Area](graphics/gui/previewArea.jpg' 'Screenshot of the Preview Area')

This is where you see images and try to judge placement and exposure.

### Preview Window
This is the closest the VOP has to an eye-piece. This is where the image can be previewed both as raw image, and after exposure. You choose what you want to see by using the CAMERA section on the right

Fun fact about it. If you think the image is too small, you can right click on this image and open it in a new tab to scrutinize details better.

### Waveforms
#### Luma Waveform
This shows a waveform representation of the brightness of the pixels.
#### RGB Waveform
This shows the same as LUMA but the RGB channels have been separated, colorised and overlayed.

At the moment there's no straight RGB Parade option.

## CAMERA

![Screenshot of the Camera Section](graphics/gui/CameraSection.jpg 'Screenshot of the Camera Section')

With this section, you control the camera. You'll be using this quite frequently to select frames you are looking at and how you want to view the image. It's also here where you do destructive captures and processing. 

### Frame
This is an integer input that functions basically as your playhead. If you want to see what the VOP will be doing on frame 12. Then enter 12 here and hit the PROJ PROBE button. 

### Sub (0-1.0)
This is an input that only applies to the PROJ PROBE button. As the VOP is built to be able to move the artworks during an exposure. When you preview the image position and rotation, you need to knkow where during the smear you want to look. It's a float input. 0.0 is the start of the smear. 1.0 is the end of the smear. And 0.5 is the middle of the smear. Very useful when you want to just look at the image without a full smear and still know where in the smear you are looking.

### PROBE PREVIEW
This sets the playhead to the selected Frame and Subframe to the inputs you set above. It performs a quick composite of all enabled layers at the selected frames. And pushes the resulting still image to the preview window. This is helpful when you want to quickly check positions without doing a full multi second exposure. It will be showing the image as it is in that sub frame but not through the Pi Camera. 

### CAM VIEW
When you have set up a smear and want to quickly check that it makes the smear you want. Then you hit the CAM VIEW. It will run the whole smear motion during a full exposure according to the exposure sheet. And then push the result to the preview window. This button does not touch the contents of the camera mag. You can safely do multiple CAM VIEW checks and waste only your time. 

This button ignores the Sub Frame input

### CAM PROBE
This one is like the PROJ PROBE. But instead of peeking on the image that will be shown on the Projector Screen, you can here peek at what is in the Camera Magazine at that frame. 

Very useful to remind yourself what the latent image in the CAM MAG looks like without doing anything destructive to it. 

This button ignores the Sub Frame input.

### COMP VIEW
This button is like the CAM VIEW and CAM PROBE combined. It runs a full exposure run of the selected frame, does a temporary double exposure composite with the frame in the CAM MAG. And pushes the result to the Preview Window. Nothing is however altered in the CAM MAG files

This one is useful to see what a full multi exposure will look like for that particular frame.

This button ignores the Sub Frame input

### LAB / INVERT
As the VOP's LIME system is based on strictly additive composites. In order to make something darker, you must use light to create darkness. To do that. You "send the cam mag to the lab" or "Invert it". You do that with this button. Once you hit it and confirm. The VOP will go through the CAM MAG and invert the channel data of all the frames. Once it is done. You can then run a job that burns in what needs to be darker. And then hit the LAB / INVERT button again in order to get back normal colors. 

Without this button. You basically cannot do holdout mattes for multiple exposure jobs. 

### EXECUTE SEQUENCE
This is the big one. When you hit it, you tell the VOP that everything is set up as you want. The VOP will then go through frame by frame according to the Exposure Sheet and do the exposures, and if previous exposures for the frames are present. It will add the new exposure to the latent image according to the LIME methodology.

This is a very destructive button. Remember. There are no undo's. If you mess up. You have to start ALL OVER AGAIN. This is a feature. Not a bug. :)

---

This page is not fully written yet.