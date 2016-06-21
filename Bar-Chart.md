### Bar Chart
The bar chart is a conventional bar chart that extends JPanel and is fully resizable.

**Initializing the Chart**

```java
BarChart bc = dataDisplay.showBarChart();
```

**Adding Values**

To add values, simply invoke the `addValue(int)` method.

```java
bc.addValue(3);
bc.addValue(8);
```

**Bar Chart Properties**

* `showBarValues()` & `hideBarValues()`