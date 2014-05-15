### Print Information

    PEData data = PELoader.loadPE(file);
    SectionLoader loader = new SectionLoader(data);
    ImportSection idata = loader.loadImportSection();
    System.out.println(idata.getInfo());

### List of Imports

--in progress--

### Access to Import Section Structures

    ImportSection idata = loader.loadImportSection();
    List<DirectoryTableEntry> dirTable = idata.getDirectoryTable();
    for(DirectoryTableEntry tableEntry : dirTable) {
        Map<DirectoryTableEntryKey, StandardEntry> map = tableEntry.getEntries();
			
        for(StandardEntry entry : map.values()) {
            System.out.println(entry.description + ": " + entry.value);
        }
    }

   