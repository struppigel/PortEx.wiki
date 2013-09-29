### Example code:

    //load the PE file data
    PEData data = PELoader.loadPE(new File("test.exe"));
    
    //get various data from coff file header
    COFFFileHeader coff = data.getCOFFFileHeader();
    MachineType machine = coff.getMachineType();
    Date date = coff.getTimeDate();
    System.out.println("machine: " + coff.getDescription(machine));
    System.out.println("date: " + date);
			
    //print all available information of the coff file header
    System.out.println(coff.getInfo());