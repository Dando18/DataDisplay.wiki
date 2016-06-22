### The Frame
The basis of the DataDisplay is a Swing JFrame. Using the default Java class gives customizability to the library.

Initialize the `DataDisplay` object using:

```java
DataDisplay dd0 = new DataDisplay();    // defaults to 1 panel within the frame
DataDisplay dd1 = new DataDisplay(4);   // number of data panels within the frame
```

The frame can be retrieved via `<DataDisplayObject>.getFrame()`.

Now regular `JFrame` methods can be called and properties accessed.