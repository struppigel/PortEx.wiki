Show export section information:

    File file = new File("sample.exe");
    String report = ReportCreator.newInstance(file).exportsReport();
    System.out.println(report);

Loading the export section:

    PEData data = PELoader.loadPE(file);
    ExportSection edata = new SectionLoader(data).loadExportSection();

Since 4.0.0 there is a convenience function to get a list of all exports:

    PEData pedata = PELoader.loadPE(file);
    List<ExportEntry> exports = pedata.loadExports();
    for(ExportEntry export : exports) {
        int ordinal = export.ordinal();
        long rva = export.symbolRVA();
        String name = ((ExportNameEntry) export).name();
    }