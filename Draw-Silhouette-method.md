`drawSilhouette(x,y,d);` method receives the x and y positions of the pixel and its depth value.
The kinect depth image is displayed in a 512x424 resolution. As this resolution does not fit within a full screen reosultion it had to be upscaled in some way. The solution to this was to draw our own pixels from squares that fits a full screen but still has the same resolution as the kinect depth image.
yProp was chosen because it works best.

And xProp takes the yProp and calculates the aspect ratio of the screen.
In essence, this calculation takes the pixel of the original depth image and translates the coordinates of that pixel to a new set of coordinates that corresponds to the full screen upscaled image.
Afterwards, those coordinates are added to two different array lists for the x and y coordinates. 