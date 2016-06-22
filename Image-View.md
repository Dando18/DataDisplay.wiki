### Image View
The [Image View class](https://github.com/Dando18/DataDisplay/blob/master/src/com/datadisplay/ImageView.java) is simple in that it displays a single image fit into the panel.

To create an Image View:

```java
DataDisplay dd = new DataDisplay();
ImageView iv = new ImageView();
```

**Displaying an Image**

Simply pass in an `Image` object to display it in the panel.

```java
iv.showImage(ImageIO.read(new File("<image path>"))); // NOTE: 'ImageIO.read(File)' throws IOException
```
