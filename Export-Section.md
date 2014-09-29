Show export section information:

    File file = new File("sample.exe");
    String report = ReportCreator.newInstance(file).exportsReport();
    System.out.println(report);

Loading the export section:

    PEData data = PELoader.loadPE(file);
    ExportSection edata = new SectionLoader(data).loadExportSection();