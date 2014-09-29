Print debug section information:

    File file = new File("sample.exe");
    String report = ReportCreator.newInstance(file).debugReport();
    System.out.println(report);

Or get specific values:

    PEData data = PELoader.loadPE(file);
    SectionLoader loader = new SectionLoader(data);
    DebugSection debug = loader.loadDebugSection();
    Long address = debug.get(DebugDirectoryKey.ADDR_OF_RAW_DATA);
    Long size = debug.get(DebugDirectoryKey.SIZE_OF_DATA);
    String type = debug.getTypeDescription();
    Date stamp = debug.getTimeDateStamp();