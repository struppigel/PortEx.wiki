### Print Information

    PEData data = PELoader.loadPE(file);
    SectionLoader loader = new SectionLoader(data);
    ImportSection idata = loader.loadImportSection();
    System.out.println(idata.getInfo());

### List of Imports

```
		ImportSection idata = loader.loadImportSection();
		List<ImportDLL> imports = idata.getImports();
		for(ImportDLL dll : imports) {
			System.out.println("Imports from " + dll.getName());
			for(NameImport nameImport : dll.getNameImports()) {
				System.out.print("Name: " + nameImport.name);
				System.out.print(" Hint: " + nameImport.hint);
				System.out.println(" RVA: " + nameImport.rva);
			}
			
			for(OrdinalImport ordImport : dll.getOrdinalImports()) {
				System.out.println("Ordinal: " + ordImport.ordinal);
			}
			System.out.println();
		}
```

### Access to Import Section Structures

    ImportSection idata = loader.loadImportSection();
    List<DirectoryTableEntry> dirTable = idata.getDirectoryTable();
    for(DirectoryTableEntry tableEntry : dirTable) {
        Map<DirectoryTableEntryKey, StandardEntry> map = tableEntry.getEntries();
			
        for(StandardEntry entry : map.values()) {
            System.out.println(entry.description + ": " + entry.value);
        }
    }

   