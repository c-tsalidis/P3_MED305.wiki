This method is in charge of calculating the center of mass of the silhouette.
`xCenterOfMassCoordinates` and `yCenterOfMassCoordinates` contain all of the x and y coordinates of the entire silhouette.

As can be seen in the code below, inside the for loop, sum all of the x and y coordinates.
Then, we calculate the average of the x coordinates with this equation: `centerOfMass_x = xCounter / counter;`, and the same for the y coordinates: `centerOfMass_y = yCounter / counter - 50;`. The '-50' when calculating the average of y is for decreasing the center of mass in the y axis by 50.

In the end, we clear out the lists of the 'xCenterOfMassCoordinates' and 'yCenterOfMassCoordinates`, to be replaced with the new silhouette of the next frame.

```java
void updateHands() {
  // get the center position of the hands by calculating the average position of all the x and y coordinates
  int counter = 0;
  float xCounter = 0;
  float yCounter = 0;
  for (int i = 0; i < xCenterOfMassCoordinates.size(); i++) {
    xCounter += xCenterOfMassCoordinates.get(i);
    yCounter += yCenterOfMassCoordinates.get(i);
    counter++;
  }
  if (counter > 25) { // only update the hand coordinates if the counter is higher than this number so as to avoid possible noises that interfere with the hand tracking
    centerOfMass_x = xCounter / counter;
    centerOfMass_y = yCounter / counter - 50;
  }
  xCenterOfMassCoordinates.clear();
  yCenterOfMassCoordinates.clear();
}
```