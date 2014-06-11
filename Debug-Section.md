Print debug section information:

    PEData data = PELoader.loadPE(file);
    SectionLoader loader = new SectionLoader(data);
    DebugSection debug = loader.loadDebugSection();
    System.out.println(debug.getInfo());

Or get specific values:

    Long address = debug.get(DebugDirectoryKey.ADDR_OF_RAW_DATA);
    Long size = debug.get(DebugDirectoryKey.SIZE_OF_DATA);
    String type = debug.getTypeDescription();
    Date stamp = debug.getTimeDateStamp();