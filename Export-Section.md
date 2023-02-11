Print export section information:

    File file = new File("sample.exe");
    String report = ReportCreator.newInstance(file).exportsReport();
    System.out.println(report);

Get a list of all exports and obtain values for export entries:

    PEData pedata = PELoader.loadPE(file);
    List<ExportEntry> exports = pedata.loadExports();
    for(ExportEntry export : exports) {
        int ordinal = export.ordinal();
        long rva = export.symbolRVA();
        String name = ((ExportNameEntry) export).name();
    }