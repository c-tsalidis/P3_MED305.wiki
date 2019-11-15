This method creates the color palette.

This method creates an array of colors at the top of the screen and inserts the colors of the palette defined in the `createColors()` method.

```Java
void showColorPalette() {
  for(int i = 0; i < numColors; i++) {
    fill(drawingColors[i]);
    rect(xColorPalette[i], 0, colorPalettesWidth, colorPaletteHeight / 2);
  }
}
```