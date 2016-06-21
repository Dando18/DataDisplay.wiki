### Cartesian Graph
The [Cartesian Graph class](https://github.com/Dando18/DataDisplay/blob/master/src/com/datadisplay/CartesianGraph.java) is an extension of JPanel. It is a functional, resizable Cartesian Coordinate system. Properties of the class are still a **WIP**. 

To create a Cartesian Graph Panel:

```java
DataDisplay dd = new DataDisplay();
CartesianGraph cg = dd.showCartesian();
```

**Plotting Points**

You can plot points using `Point(x,y)` or `(x,y)`

```java
cg.plot(new Point(x,y));
cg.plot(x,y);
```

**Interpolating Points**

Interpolate points using a [Lagrange Polynomial](https://en.wikipedia.org/wiki/Lagrange_polynomial) 

```java
cg.setConnectPoints(true); // must call to show interpolation
cg.interpolatePoints();
cg.showEquation();         // displays Lagrange polynomial equation in top left (optional)
```

or you can use [Linear Interpolation](https://en.wikipedia.org/wiki/Linear_interpolation)

```java
cg.setConnectPoints(true); // must call to show interpolation
cg.linearInterpolation();
```

**Panel Properties**

The panel has several editable properties:
* `setPointColor(Color)` & `getPointColor()`
* `setLineColor(Color)` & `getLineColor()`
* `setConnectPoints(boolean)` & `getConnectPoints()`
* `setPrecision(int)` & `getPrecision()`

Show Data Calculations:
* `showMean()` & `hideMean()`
* `showStandardDeviation()` & `hideStandardDeviation()`
* `showLeastSquaresLine()` & `hideLeastSquaresLine()`
* `showLabels()`& `hideLabels()`
* `showGrid()` & `hideGrid()`