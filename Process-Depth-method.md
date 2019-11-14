In order to get and process the data coming from the kinect, we created a method called `processDepth()`.
As can be seen in the code below, first we get the kinect's raw depth data, and store it into an integer array depth:  `int [] depth = kinect.getRawDepth();`.

This data that we get is one dimensional, and in order to make it into a two-dimensional array we used a double for loop referring to the x and y coordinates of each of the depth integers of the array.
Therefore it connects a depth value to every pixel of the image that we want to display. In order to do this, we need to use this equation `x + y * kinect.depthWidth;` to give an identifier to each pixel in the array. This function goes through every pixel in the array column by column and gives them and identifying number so they can be called later in the program.

Aftwerwards, if the depth is in between the silhouette thresholds, then we display that pixel with the `drawSilhouette(x, y, d);` method, and we pass it corresponding x and y coordinates, as well as the depth number.

`void processDepth() {

  int [] depth = kinect.getRawDepth(); // get the depth values ranging from 0-4500 from the kinect

  int skip = 1;

  for (int x = 0; x < kinect.depthWidth; x += skip) {

    for (int y = 0; y < kinect.depthHeight; y += skip) {

      int offset = x + y * kinect.depthWidth;

      int d = depth[offset]; // get the depth value corresponding to the current pixel

      if (d > minSilhouetteThreshold && d < maxSilhouetteThreshold) {

        drawSilhouette(x, y, d);

      }

    }

  }

}`

![](https://i.imgur.com/PKLXXxw.png)


