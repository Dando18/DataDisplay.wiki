### Cartesian Graph
The Cartesian Graph class is an extension of JPanel. It is a functional, resizable Cartesian Coordinate system. Properties of the class are still a **WIP**. 

To create a Cartesian Graph Panel:

    DataDisplay dd = new DataDisplay();
    CartesianGraph cg = dd.showCartesian();

**Plotting Points**

You can plot points using `Point(x,y)` or `(x,y)`

    cg.plot(new Point(x,y));
    cg.plot(x,y);

**Panel Properties**

The panel has several editable properties:
* `setPointColor(Color)` & `getPointColor()`
* `setConnectPoints(boolean)` & `getConnectPoints()`
