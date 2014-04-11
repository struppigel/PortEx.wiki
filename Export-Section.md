Show export section information:

    File file = new File("src/main/resources/testfiles/DLL2.dll");
    PEData data = PELoader.loadPE(file);
    ExportSection edata = new SectionLoader(data).loadExportSection();
    System.out.println(edata.getInfo());