Here's a rundown of terminology that I'll use throughout this project, both in code and in documentation.

When possible. I should give each their own wiki page. 

- Animation Desk Mode (ADM) - This is a mode of the VOP that 
- Frame - This is the image being worked with at each moment. 
- MultiDimensional Smear (MDS) - When doing a multidimensional smear. You can create more varied motion. Since you can here describe in detail the movement of what each frame should be doing, we are free to make a smear for example vertical. But move that smear horizontally between the frames. 
- Smear - A term to describe the resulting image after it's been exposed to the camera during movement. 
- Simple Superman Smear (SSS) - Look up the intro title sequence to Superman (1978). In essence. It's like a motion blur that is not restrained by its framerate. So the smear can extend long outside the movement that a regular motion picture camera can create. It however cannot change that path during the run. For that, you need MDS. 
- Time-Slice - When the VOP is drawing the image to the Monitor. It does so in individual Time-Slices. During long exposure, the camera will see all those slices and build its exposure with them. making a smear
- X-Sheet - This is a spreadsheet detailing what each property should be doing and how to interpolate between them. When loaded into the VOP. It will generate the frame by frame entries for you. You theoretically COULD fill all the fields with all the frames rows. But I probably wouldn't, if I did the interpolator correctly. If the name reminds you of what is used in normal animation. It's because that is what it's designed like. 
    -  subX-Sheet - This is X-Sheet that in a MultiDimensional Smear (MDS) describes what the image should be doing during a frame. Not used with SSS runs. 
- VOP - Video Optical Printer.  The whole system. It is a mad hybrid of an Animation Stand, An Optical Printer, A Scanimate, and ILM's Volume tech. 
- 