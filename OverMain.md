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
This buttons tells the VOP to scale the mags 3D world 