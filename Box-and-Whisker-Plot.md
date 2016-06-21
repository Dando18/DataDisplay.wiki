### Box and Whisker Plot
Conventional [box and whisker plot](https://en.wikipedia.org/wiki/Box_plot) (also called box plot). Extends JPanel.

**Initializing the Box Plot**

```java
DataDisplay dd = new DataDisplay();
BoxAndWhiskerPlot bawp = dd.showBoxAndWhiskerPlot();
```

**Adding Plots**

```java
ArrayList<Double> al = new ArrayList<Double>();
al.add(5);
.
.
.
al.add(85);
bawp.addPlot(al);
bawp.addValues(1.0,2.0,7.0,9.0,35.0);        // NOTE: Creates a new Box Plot
```