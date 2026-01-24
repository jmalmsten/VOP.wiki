I'm not quite sure how necessary it would be for the setup of others. But. In my initial testing. I found that if not modified, my Pi5 16GB and the my particular HDMI screen used for testing had real trouble negotiating what pure black would be. 

As it was revealed. My monitor requested a video feed with limited RGB values, the Pi5 dutifully complied, but then the monitor did not map the lowest values of the incoming signals to its darkest possible colors. This resulted in an image with needlessly milky blacks and wrecked havoc with the resulting camera image. And would have destroyed my later efforts to do multiple exposures. 

I'll need to detail the changes I made to force full RGB signals (0-255 range for all three channels). But I need to find out what I did first. 