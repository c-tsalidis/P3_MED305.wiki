This method is in charge of allowing the drawings of the user to stay displayed on the canvas.

First, we get the current canvas image with `PImage currentCanvas = get();`. `PImage previousFrameDrawingImage` is the image that's shown first on the `draw()` method. It's the first thing that's displayed onto the canvas, and on top of it, the users draw; and we load the pixels of this image.

Then, we go through each pixel of the current image canvas.
If a certain pixel's color is not the same as the silhouette's color, and it's not the same as the current drawing color, then set that pixel's color to the same color as the one in the current canvas.
On the other hand, if this pixel's color is the same as the current drawing color, then change this specific pixel's color to the current drawing color. Finally, we update the pixels of the `previousFrameDrawingImage`image.

```java
void getCurrentDrawingImage() {
  PImage currentCanvas = get(); // get the current frame image
  previousFrameDrawingImage.loadPixels(); // load the previous image pixels
  for (int x = 0; x < currentCanvas.width; x++) {
    for (int y = 0; y < currentCanvas.height; y++) {
      int loc = x + y * currentCanvas.width;
      if (color(currentCanvas.pixels[loc]) != silhouetteColor && color(currentCanvas.pixels[loc]) != currentDrawingColor) previousFrameDrawingImage.pixels[loc] = currentCanvas.pixels[loc];
      else if (color(currentCanvas.pixels[loc]) == currentDrawingColor) previousFrameDrawingImage.pixels[loc] = currentDrawingColor;
      // else if (color(currentCanvas.pixels[loc]) == silhouetteColor) previousFrameDrawingImage.pixels[loc] = backgroundColor;
    }
  }
  previousFrameDrawingImage.updatePixels(); // update the previous image pixels
}
```