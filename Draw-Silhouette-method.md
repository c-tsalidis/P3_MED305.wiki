`drawSilhouette(x,y,d);` method receives the x and y positions of the pixel and its depth value.
The kinect depth image is displayed in a 512x424 resolution. As this resolution does not fit within a full screen reosultion it had to be upscaled in some way. The solution to this was to draw our own pixels from squares that fits a full screen but still has the same resolution as the kinect depth image.
yProp was chosen because it works best.

And xProp takes the yProp and calculates the aspect ratio of the screen.
In essence, this calculation takes the pixel of the original depth image and translates the coordinates of that pixel to a new set of coordinates that corresponds to the full screen upscaled image.
Afterwards, those coordinates are added to two different array lists for the x and y coordinates. 

The method then takes the variable d (distance) from the method `processDepth();` and telling the program to draw rectangles based where the distance is less than the minimum drawing threshold `minDrawingThreshold` then it will fill those rectangles with the `currentDrawingColor`. This is waht enables the user to draw on the canvas with their hands, by creating rectangles when the user passes over the threshold. else it will draw the silhouette from smaller sized rectangles as to make the silhouette appear see-through.

```Java
void drawSilhouette(int _x, int _y, int d) {
  float yProp = 3; // y proportion
  // newWidth = newHeight * aspectRatio;
  float xProp = yProp * (kinect.depthWidth / kinect.depthHeight); // x proportion
  // if (_x * xProp < 150 && _y * yProp < 150) return; // there are some dots in tge upper left corner that are annoying, so just don't paint them. Alternatively, filter the noise
  xCenterOfMassCoordinates.add(_x * xProp);
  yCenterOfMassCoordinates.add(_y * yProp);
  if ( d < minDrawingThreshold) {
    fill(currentDrawingColor);
    ellipse(_x * xProp, _y * yProp, 5, 5); // create a rectangle for showing the hands
  }
  else {
    fill(255);
    rect(_x * xProp, _y * yProp, 2, 2); // create a rectangle for showing the silhoutte
  }
} 
```