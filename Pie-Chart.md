### Pie Chart
The pie chart is a conventional pie chart that extends `JPanel` and is fully resizable.

**Instantiating the Pie Chart**

```java
PieChart pc = dataDisplay.showPieChart();
```

**Adding Values**

Pie Chart percentages should be given as doubles less than 1, where the sum of all the percentages is less than or equal to 1. If the sum surpasses 1, then an `IllegalArgumentException` will be thrown.

```java
pc.addPercentage(0.1);
```

**Pie Chart Properties**