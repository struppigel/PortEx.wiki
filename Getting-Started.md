### Report Creation

The tools package of PortEx has a ReportCreator, which prints all available file information with a nice formatting, or returns a report string for the information of your interest.

```
// load the PE file data
PEData data = PELoader.loadPE(new File("myfile"));
        
//Print report
ReportCreator reporter = new ReportCreator(data);
reporter.printReport();
        
//Get report parts
String anomalyReport = reporter.anomalyReport();
String importsReport = reporter.importsReport();
```

### Header Information
    //load the PE file data
    PEData data = PELoader.loadPE(new File(args[0]));
			
    //get various data from coff file header and print it
    COFFFileHeader coff = data.getCOFFFileHeader();
    MachineType machine = coff.getMachineType();
    Date date = coff.getTimeDate();
    int numberOfSections = coff.getNumberOfSections();
    int optionalHeaderSize = coff.getSizeOfOptionalHeader();
			
    System.out.println("machine type: " + COFFFileHeader.getDescription(machine));
    System.out.println("number of sections: " + numberOfSections);
    System.out.println("size of optional header: " + optionalHeaderSize);
    System.out.println("time date stamp: " + date);
		
    List<String> characteristics = coff.getCharacteristicsDescriptions();
    System.out.println("characteristics: ");
    for(String characteristic : characteristics) {
        System.out.println("\t* " + characteristic);
    }

If printing information is the only purpose the same can be achieved by getting the info string:
		
    //print all available information of the coff file header
    System.out.println(coff.getInfo());

###Standard Section Information

You are able to get information about standard sections like the import section or the resource section.
In order to do that use the SectionLoader. The following example shows how to print import information of the PE file:

    PEData data = PELoader.loadPE(file);
    SectionLoader loader = new SectionLoader(data);
    ImportSection idata = loader.loadImportSection();
    System.out.println(idata.getInfo());

###Miscellaneous

The data directory entries can be mapped to the sections they are within. The following example shows how to get the corresponding section name and file offset the data directory entry points to.

    PEData data = PELoader.loadPE(file);

    SectionTable table = data.getSectionTable();
    Map<DataDirectoryKey, DataDirEntry>  dataDirEntries = data.getOptionalHeader()
				.getDataDirEntries();
    for (DataDirEntry entry : dataDirEntries.values()) {
        System.out.println(entry);
        System.out.println("calculated file offset: "
					+ entry.getFileOffset(table));
        System.out.println("section name: "
					+ entry.getSectionTableEntry(table).getName());
        System.out.println();
    }
