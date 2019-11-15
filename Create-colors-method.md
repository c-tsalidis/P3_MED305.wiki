This method defines the colors that the user is able to choose between.

Firstly the method creates an int for how many colors are present in the ui. 
The color palette width is equal to the width of the screen minus the width of the eraser and then devided be the length of the color array. the color array `drawingColors[]` has a length of 6 which is defined by the global varable `int numColors = 6;`. The indeces of the array are manually changes two represent the 6 different colors currently available to the user.

The for loop then creates the colors based on the length of the drawing colors array.

```Java
  int colorCounter = 0;
  colorPalettesWidth = ((width - eraserWidth) / drawingColors.length);
  drawingColors[0] = color(#FFFF00); // yellow
  drawingColors[1] = color(#FFA500); // orange
  drawingColors[2] = color(#FF0000); // red
  drawingColors[3] = color(#FF00FF); // purple
  drawingColors[4] = color(#0000FF); // blue
  drawingColors[5] = color(#00FF00); // green
  for(int i = 0; i < drawingColors.length; i++) {
    xColorPalette[i] = colorCounter;
    colorCounter += colorPalettesWidth;
  }
}
```