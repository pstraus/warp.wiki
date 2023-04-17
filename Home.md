# Introduction
This repository tracks my own investigations for descintillation.  There are many established researchers out there with some fantastic results.  My goal here is to test some naive approaches for my own educational use.  So far, there's some successs.  

# Data
Data with atmospheric turbulence isn't always freely available, although I've found some from several academic labs.  

#Approach(es)
## Current State
I've been able to achieve some limited results using a relatively straightforward approach: generate a reference image (here I used averaging), determine the change from the current image, and warp back.  The advantage of warping over straight averaging is it preserves fine features which tend to be destroyed by simple averaging.

## Planned 
Reference generation is a tricky business.  It performs poorly when the underlying scene is truly changing (eg: a  moving car, panning the camera, etc.).  The ultimate goal is to identify the distortion in the image without relying on strong assumptions.

