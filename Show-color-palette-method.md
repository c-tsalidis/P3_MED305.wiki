This method creates the color palette.

This method creates an array of colors at the top of the screen and inserts the colors of the palette defined in the `createColors()` method.

```Java
void updateCurrentDrawingColor() {
  for(int i = 0; i < numColors; i++) {
    if(centerOfMass_x > xColorPalette[i] && centerOfMass_x < xColorPalette[i] + colorPalettesWidth) currentDrawingColor = drawingColors[i];
  }
}
```