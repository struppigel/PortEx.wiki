Show export section information:

    File file = new File("src/main/resources/testfiles/DLL2.dll");
    PEData data = PELoader.loadPE(file);
    System.out.println(new ReportCreator(data).exportsReport());

Loading the export section:

    ExportSection edata = new SectionLoader(data).loadExportSection();