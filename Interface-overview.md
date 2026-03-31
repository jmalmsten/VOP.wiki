# A brief overview of the GUI

When successfully booted up. You should find the web bases GUI for the VOP at the adress `http://<PI_IP>:5000`.

It should look something like this: 

![Overview of VOP interface](graphics/vopOverview.png)

Here follows a brief tour of the interface. 

## STATUS BAR
At the top, you have a full width **status bar**. As its name suggests, it shows the current status of the VOP.
 - **Top left**, there's the VOP title.
 - **Top right**. An Online/Offline status indicator. - If it says ONLINE it should be able to communicate with the VOP. 
 - **Lower left**. The status bar itself. It shows what is going on on the VOP. And if there has been a job run. A link to the latest workprint should be available here.
 - **Lower right**. A set of three buttons.
    - **PANIC/ABORT**. If you triggered a long job with the wrong settings and just want to stop the presses. Press this button. It will ask you to confirm your intent, because this could ruin a job. 
    - **NUKE MAG**. When you are sure you don't want to keep the content of the Camera Mag. You press this button. It'll ask you to confirm this before actually committing the erasure. This is not easily undoable. 
    - **NUKE JOB**. When you are working in the VOP. A file is created and maintained by the VOP called current_job.json. This is so that a finely honed exposure sheet can survive a simple page refresh. If you press the **NUKE JOB** button. That file gets erased from the drive. And the VOP will resort to the default values that are in the /configs/default_job.json.

## MAIN SECTION
Here's the main work area. Taking it clockwise.

- **Preview area**. Here is an area that shows the current state of the artwork at a given point in time. 

    - When using **PROJ PROBE** you get the image that's going to be sent to the HDMI monitor. No optical distortions. 

    - When using **CAM VIEW** a single frame of smear is produced, exposed but not put through the **LIME** system.

- On the right hand we have all the settings for a job that's static throughout its runtime.

    - **PROBE / PREVIEW** - 
        - Here we direct the playhead of the VOP to show us what the artwork will be doint/look like.
            - **Frame** - This is the whole frame the probe is pointing at.
            - **Sub (0-1.0)** - This is the subframe. It is ignored for the preview when using **CAM VIEW** because that button relies on completed exposures. It is expressed as a float between 0 and 1.0. Halfway point between the start and end is 0.5. I'm sure you get the drift of what it does.
    
        - **PROBE** - This takes the values above and finds where the artwork should be at that very subframe. Useful to use this when quickly checking where the artworks start, stop, middle and everywhere else will be during an exposure. 
        - **CAM VIEW** - This takes the Frame number. Finds out which frame it is on the exposure sheet and does a full smear exposure. But doesn't put it through the LIME system. And doesn't save it in the CAM MAG. This is useful to just check what the exposure of this frame will be. 
        - **EXECUTE SEQUENCE** - This is the GO button. When you press it. you started the dance of the VOP. It goes through all the frames one by one. Does a smear animation on each and doesn't really calm down until it's all over. 
    
    - **PROJECTION MAG** - Also affectionately called "PROJ MAG" or "ProjMag". This is one of the images you can load into the VOP to be shown on screen. 
        - **Active Image** - Filename of the active image. 
        - **UPLOAD** - Click here to upload your artwork to the VOP. It will be saved in the folder called "ProjMag" 
        - **NUKE** - If you need to get rid of the artwork. You press this button. But as the action is kindof destructive by design. You should get a warning message. Confirm and the ProjMag folder gets emptied out.
        - **RefZ (Fit)** - This is a reference distance where the artwork at the world scale will fit the camera frustum. Usually -1.0.
        - **World Scale** - A float value showing how much the artwork will need to be enlarged or shrunk to fit the camera frustom. Usually 1.0. But end users can choose any numbers they deem fit. 
        - **FIT FOV** - This takes the inputs from the previous two inputs (RefZ and Worl SCale). Then it calculates the multiplication factor needed to make the artwork fit perfectly. No cropping. 

    - **PROJECTION BIPACK** - Like the PROJ MAG" It takes an image. It calculates its size and lets you see it when in view of the virtual camera. All controls are the same as in ProjMag. 

    During a run and CAM VIEW operations. The two resulting images of both PROJ MAG and PROJ BIPACK are combined with a simple multiply Blending mode. 

    - **HARDWARE CONSTANTS** - Other constants of the hardware. 
        
        - **FOV** - The Field of Vew of the virtual camera this all relies on. It also is taken into account when making the calculations for FIT FOV above. Default is 45 degrees. USer discretion holds control here. 

        - **Cam Res** - The set resolution of the real life camera. Consult your documentations for what numbers to put here.

        - **FPS** - This value doesn't really do much during a JOB. but the workprint needs a framerate to run at. (default is 2028x1520 as it is half res or rather quarter rez compared with the full resolution)
        - **Gain**

    