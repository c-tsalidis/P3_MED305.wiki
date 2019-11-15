The `keyPressed()` method is called every time the user presses a key on the keyboard.

On the one hand, if the key pressed corresponds to the Upper arrow in the keyboard, then the drawing will be erased.
The way it does this is by going through each pixel of the image that's displayed to the user as the background image: `previousFrameDrawingImage`.

First, we load the pixels of said image, then we go through each pixel and set its colors to the same color as the background color. So, in that sense, when we are changing the color to the background color, we achieve the same concept as erasing.

The `loc` variable refers to the location of the pixel in a one-dimensional array. The equation `int loc = x + y * previousFrameDrawingImage.width;` is the same as the one used to calculate the `offset` in the `processDepth()` method. It goes from a two-dimensional space with x and y coordinates to a one-dimensional space. The reason for this is because the pixels of the image are contained in a one-dimensional array, so to access them we need the equivalent of the pixel location in a one-dimensional array. Lastly, we update the image's pixels.

On the other hand, if the key pressed corresponds to the Right arrow in the keyboard, then we save the current image in the canvas to the user's device where the Processing sketch folder is located at. This drawing is saved as a PNG file, with the name of the file being 'drawing' followed by the `frameCount` value. For more information on the `saveFrame()` method follow this [link](https://processing.org/reference/saveFrame_.html).

```java
void keyPressed() {
  // if the user presses the 'UP' key on the keyboard, then replace every pixel of the canvas with the background color
  if (keyCode == UP) {
    previousFrameDrawingImage.loadPixels();
    for (int x = 0; x < previousFrameDrawingImage.width; x++) {
      for (int y = 0; y < previousFrameDrawingImage.height; y++) {
        int loc = x + y * previousFrameDrawingImage.width;
        previousFrameDrawingImage.pixels[loc] = backgroundColor;
      }
    }
    previousFrameDrawingImage.updatePixels();
  }
  // if the user presses the 'RIGHT' key on the keyboard, then save the current frame to the device as a .png file
  if (keyCode == RIGHT) saveFrame("Drawing-######.png");
}
```