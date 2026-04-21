This overview was last rewritten before v0.6.3 so probably is outdated. 

# A brief overview of the GUI

When successfully booted up. You should find the web bases GUI for the VOP at the adress `http://<PI_IP>:5000`.

It should look something like this: 

![Overview of VOP interface](graphics/vopOverview.png)

Here follows a brief tour of the interface (I'm planning on giving each bit here its own wiki page). 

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

    During a run and CAM VIEW operations. The two resulting images of both PROJ MAG and PROJ BIPACK are combined with a simple multiply Blending mode. This means that bright pixels in either image gets transparent. Dark pixels become opaque. This mimics the reality of bipacking two pieces of film in a projector. Light can travel through the light areas of both but is stopped by dark areas, producing dark areas. 

    - **HARDWARE CONSTANTS** - Other constants of the hardware. 
        
        - **FOV** - The Field of Vew of the virtual camera this all relies on. It also is taken into account when making the calculations for FIT FOV above. Default is 45 degrees. USer discretion holds control here. 

        - **Cam Res** - The set resolution of the real life camera. Consult your documentations for what numbers to put here.

        - **FPS** - This value doesn't really do much during a JOB. but the workprint needs a framerate to run at. (default is 2028x1520 as it is half res or rather quarter rez compared with the full resolution of the PiCamHQ)
        - **Gain** - This is a simple gain applied to the image signal. It brings up the brightness, but also pulls up the noise. Use with caution. Usually the VOP is doing several seconds of exposure so the problem is too much light, not too little. But the control is here if you want it. 
        - **AWB R** & **AWB B**. These are used for whitebalance. There is no control for the green channel. To control the amount of green, move both the Red and Blue channels equal amounts. 
        - **Comp** - The images produced with the VOP are saved as TIFF files. With this control, you can control if you want it to be fully uncompressed, or if you want a lossless ZIP compression to get the file size a bit down.
        - **Mono** - Dropdown menu enables a special mode of the VOP that takes out any color that is in the source artworks. Renders the smears in monochrome. The camera uses that for exposure and either just pass it off to the LIME system like that (getting rid of any whitebalance or other unwanted color issues). Or if you use a camera gel (CG) It first multiplies the CG color onto the image before going to the LIME system. 
## EXPOSURE SHEET
On the Left side under the preview window, you have the Exposure Sheet. Any person trained for classical animation should understand the main idea here. Each row has a keyframe. Each column has a value that describes what the artwork should be doing. 

But before that, we need to set which mode we want to work with. 

- **Mode** - This is where you select wether the smears should be simple SSS smears that act like overpowered motion blur. Or if you want the added complexity of the MDS system.

Since the SSS Exposure Sheet has the simpler setup we'll start by going through those. First, the inputs that are common to both modes.

- From left to right, they are: 

    - **#** - This is a non-interactive counter that is there for your reference. It just counts the number of active keyframes. 
    - **FR** - This is the Master Frame that the keyframe is controlling. Since you don't want to input 200 rows of data in a 200 frame exposure sheet, you simply define key points where things should be at any particular frame. And the FR input says which frame this row describes. 
    - **INT** - Interpolation. This tells the interpolator how to move the artworks between the keyframes. It has two options.
        - **SMOOTH** - Trying to make curves that pass through the keyframes. Also eases the motion in and out.
        - **LINEAR** - This goes for a more robotic linear movement with as little interpolation as possible. 
    - **C** - Short for Corner. Used with the Smooth interpolator. This should turn the point into a sharp corner. So you can be more creative with the curve that's produced.
    - **POS (X,Y,Z)** - This describes the position of the artworks pivot point. It's written as three signed floats separated by commas. 
        - **X** - the horizontal position. 0.0 being middle of the camera view 
        - **Y** - The vertical position. 0.0 being middle of the camera view
        - **Z** - Distance from the virtual camera. 0.0 being at the cameras position. Negative numbers are in front of the camera. Positive are behind the camera. 
    - **ROT (P,R,Y)** - This describes the artworks rotation in three signed floats. Important note here is that one unit of rotation. Like going from 0 to 1. Is a full rotation. If you want to rotate it to 90 degrees. You enter 0.25. As that is 360/4. I set it up like this because I don't want to have to manually calculate how many degrees a 9½ rotations is. I just want to enter 9.5 and the VOP does it for me. 
    - **BP POS (X,Y,Z)** & **BP ROT (P,R,Y)** - As the BiPack artwork should be able to do the exact same things as the Projection Mag artwork, these function exactly like the inputs just described above. 
    - **PG** - Projection Gel. This is a color input that applies a full screen color to the artwork with multiplication. This is done on the projection side. Meaning you should be able to see its result on screen with probes and Cam View. 
    - **CG** - Camera Gel. This simulates a color filter on the camera side. It takes the incoming image and multiplies it with its color value. Especially useful with the Mono Mode active. 
    - **EXP** - Exposure Time. This is the time the camera is taking in the incoming light. It is expressed in float seconds. 1.0 being one second. 20.25 is 20 and 1/4 seconds. Longer exposures allow for smoother smears as the smear movement is rendered at the HDMI monitor's refresh-rate. It also makes the image brighter. But beware of hot pixels in the camera sensor. They tend to show up on longer exposures.  Balance this with the Gain and needs of the job. 
    - **SD** - Smear Distance (ONLY IN SSS MODE) - This sets how far the smear should go in number of frames. It's input as a float. a value of 2 means it's moving through two frames worth of movement during the exposure. The longer you make this, the more you need to consider the length of exposure to keep the smear smooth.
    - **PH** - Phase (ONLY IN SSS MODE)- This is a float between 0.0 and 1.0. It controls if the smear should start at the keyframe's position (0.0) or end at the keyframe's position (1.0). Or if the smear should go out from both of the sides of the keyframe (In between 0.0 and 1.0). It might not sound that useful at first thought. But it becomes crucial during multiple exposures to know that you can put a sharp un-smeared artwork anywhere you want on a previous exposure of the same artwork smeared.
    - **X** - Button. This deletes the keyframe. 

    - **+ ADD SSS KEYFRAME** - (ONLY IN SSS MODE) - This adds a new keyframe to the exposure sheet. 

If you go and activate the MDS mode. You lose the **SD** and **PH** inputs, but instead, each keyframe gets two extra rows. 

- Indicated with **STRT** (Start) and **STOP** (Stop). They describe what the artwork should be doing during the smear. As the MDS system doesn't rely on the master keyframes for the movement of the artwork during exposures. You need to describe them yourself.

    - **POS (X,Y,Z)** and **ROT (P,R,Y)** do the exact same as the master key's equivalents. Only thing to remember is that they have their center set as the Master Key's center. So. If you rotate the master key with 0.5. That means that positive values in the smear keys go away from the camera, not towards it. And the same goes for the rotation. 0.5 rotation in any axis on the master key means that if you put in 0.1 on the smear keyframe, it takes the 0.5 rotation and adds the 0.1 to it. Becoming 0.6. 

    - **PG** - You can change the color of the Projection Gel over the time of the smear. So you can have it move from Blue to Red during the smear. 

    - **CG** - In MDS. There is no concept of Camera Gel changing during exposure. Because the Camera Gel is only applied after the exposure is done. 

- **+ ADD MDS MASTER KEY** - The add button will change name to this when MDS mode is active. 

## Cheat Sheet
At the bottom of the VOP, there's a glossary trying to explain what each input does.