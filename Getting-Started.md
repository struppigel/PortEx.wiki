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
    SectionTable table = data.getSectionTable();
    SectionLoader loader = new SectionLoader(table, data.getOptionalHeader(), file);
    ImportSection idata = loader.loadImportSection();
    System.out.println(idata.getInfo());

###Dumping

You can dump certain parts of the PE file. This example shows how to dump the MS DOS load module:

    MSDOSLoadModule loadModule = new MSDOSLoadModule(msdosHeader, file);
    byte[] dump = loadModule.getDump();

In the tools package further dumping options are provided, like dumping an overlay:

    Overlay overlay = new Overlay(file, outFile);
    overlay.dump();

###Signature Scanning

Search for signatures of compilers and packers in a PE file. The epOnly flag denotes if the scanner only searches at the entry point for signatures (which is more fast and robust) or searches the whole file (which might be useful if nothing is found otherwise).

    SignatureScanner scanner = SignatureScanner.getInstance();
    boolean epOnly = true;
    File file = new File("peid.exe");
    List<String> results = scanner.scanAll(file, epOnly);
    for(String signature : results) {
        System.out.println(signature);
    }

The default implementation uses the userdb.txt database from PEiD. However you can load and use your own database:

    List<Signature> signatures = SignatureScanner.loadSignatures(new File("testuserdb.txt"));
    SignatureScanner scanner = new SignatureScanner(signatures);

###Java Wrapper Scanning and dumping of embedded JAR/ZIP/.class files

Jar2ExeScanner enables you to scan for java to exe wrappers in a PE file. You can create a scan report like this:

    Jar2ExeScanner scanner = new Jar2ExeScanner(new File("launch4jexe.exe")); 
    System.out.println(scanner.createReport());

You are able to dump embedded files found in the PE. The following example shows how to dump an embedded jar or zip file.

    List<Long> addresses = scanner.getZipAddresses();
    int i = 0;
    for (Long address : addresses) {
        i++;
        scanner.dumpAt(address, new File("dumped" + i + ".jar"));
    }

Detailed information on the signatures found during the scan can be retrieved like this.

    Jar2ExeScanner scanner = new Jar2ExeScanner(new File("launch4jexe.exe"));
    List<MatchedSignature> result = scanner.scan();
    for(MatchedSignature sig : result) {
        System.out.println("name: " + sig.name);
        System.out.println("address: " + sig.address);
        System.out.println("epOnly: " + sig.epOnly);
        System.out.println("signature: " + sig.signature);
        System.out.println();
    }

###Miscellaneous

The data directory entries can be mapped to the sections they are within. The following example shows how to get the corresponding section name and file offset the data directory entry points to.

    PEData data = PELoader.loadPE(file);

    SectionTable table = data.getSectionTable();
    List<DataDirEntry> dataDirEntries = data.getOptionalHeader()
				.getDataDirEntries();
    for (DataDirEntry entry : dataDirEntries) {
        System.out.println(entry);
        System.out.println("calculated file offset: "
					+ entry.getFileOffset(table));
        System.out.println("section name: "
					+ entry.getSectionTableEntry(table).getName());
        System.out.println();
    }
