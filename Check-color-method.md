This method contains the functionality of checking which color the user is drawing with and if the user wants to erase.

Firstly it creates a line for where the eraser is. Then it checks if the center of mass of the user's silhouette is less than the y coordinates of the color palette and will then update the current drawing color to be the color that they want. The method does the same when checking if the user is selecting the eraser.

The method then creates a rectangle in the bottom left corner that is colored the same as the selected color.

``` Java
void checkColor() {
  stroke(255);
  // line(0, colorPaletteHeight, width, colorPaletteHeight);
  line(width - eraserWidth, 0, width - eraserWidth, height);
  noStroke();
  if (centerOfMass_y < colorPaletteHeight) updateCurrentDrawingColor(); // check if the user has the center of mass over a certain color in the color palette, and if so, update the color to the corresponding one
  if (centerOfMass_y > colorPaletteHeight && centerOfMass_x > (width - eraserWidth)) currentDrawingColor = backgroundColor; // activate the eraser if the user is selecting the eraser
  // feedback to the user of the current drawing color
  fill(currentDrawingColor);
  rect(20, height - 50, 100, 30);
}
```