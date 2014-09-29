### PE Structure Image

You can get a quick overview for the structure of a PE file by using the PE Visualizer tool. The tool creates a buffered image that shows your PE file.

![visualizer example](https://pbs.twimg.com/media/BpItIl_IYAA41iE.jpg)

The following example writes an image of the PE file's structure to disk:

   File peFile = new File("WinRar.exe");
   Visualizer visualizer = new VisualizerBuilder().build();
   visualizer.writeImage(peFile, new File("image.png"));;

### Change the Appearance

Use the visualizer builder to change the look of your image:

    visualizer = new VisualizerBuilder()
            .setPixelated(true)
            .setHeight(800)
            .setFileWidth(600)
            .setLegendWidth(300)
            .setPixelSize(10)
            .setAdditionalGap(3)
            .setBytesPerPixel(10, file.length())
            .setColor(ColorableItemKey.SECTION_TABLE, Color.BLUE)
            .build();

If you want one square pixel to represent an exact number of bytes, you can do this. With the following option one square pixel would represent exactly 10 bytes. The height of the image is changed accordingly.

    new VisualizerBuilder().setBytesPerPixel(10, file.length()).build();

### Local Entropy Image

You can create an image of the local entropies and append it to the structure image:

     BufferedImage leftImage = visualizer.createEntropyImage(peFile);
     BufferedImage rightImage = visualizer.createImage(peFile);
     BufferedImage appendedImage = ImageUtil.appendImages(leftImage, rightImage);

![visualizer entropy example](https://pbs.twimg.com/media/BsRiQEtIIAETNRx.png)