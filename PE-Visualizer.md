### PE Structure Image

You can get a quick overview for the structure of a PE file by using the PE Visualizer tool. The tool creates a buffered image that shows your PE file.

![visualizer example](https://pbs.twimg.com/media/BpItIl_IYAA41iE.jpg)

The following example creates a BufferedImage and writes it to disk:

    File file = new File("WinRar.exe");
    PEData data = PELoader.loadPE(file);
    Visualizer visualizer = new Visualizer(data);
    BufferedImage image = visualizer.createImage();
    ImageIO.write(image, "png", new File("image.png"));

### Change the Appearance

Use parameters to change the look of your image:

    visualizer.setPixelated(true);
    visualizer.setHeight(800);
    visualizer.setFileWidth(600);
    visualizer.setLegendWidth(300);
    visualizer.setPixelSize(10);
    visualizer.setAdditionalGap(3);

If you want one square pixel to represent an exact number of bytes, you can do this. With the following option one square pixel would represent exactly 10 bytes. The height of the image is changed accordingly.

    visualizer.setBytesPerPixel(10);

### Local Entropy Image

You can create an image of the local entropies:

    BufferedImage entropyImage = visualizer.createEntropyImage();

![visualizer entropy example](https://pbs.twimg.com/media/BsRiQEtIIAETNRx.png)