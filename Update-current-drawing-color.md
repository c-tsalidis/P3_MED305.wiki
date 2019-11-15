This method updates the current drawing color of the user.

In a for loop it checks if the user's center of mass is within the coordinates area of each of the colors. The color pallette is created within an array and therefore the center of mass is dependent on the index number of the colors. When the center of mass passes into one of the colors, it changes the current drawing color to the color selected.

```Java
void updateCurrentDrawingColor() {
  for(int i = 0; i < numColors; i++) {
    if(centerOfMass_x > xColorPalette[i] && centerOfMass_x < xColorPalette[i] + colorPalettesWidth) currentDrawingColor = drawingColors[i];
  }
}
```