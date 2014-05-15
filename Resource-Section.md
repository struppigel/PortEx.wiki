## Loading the resource section

Like other special sections the resource section is loaded via the section loader. The section loader determines the location of the resource section, extracts the neccessary bytes from the file for you and creates the resource section instance.

    File file = new File("WinRar.exe");
    PEData data = PELoader.loadPE(file);
    ResourceSection rsrc = new SectionLoader(data).loadResourceSection();

## Fetching all resources

The resource section instance can return a list of all resources for you. This will also load the raw data of the resources into memory.

Get all resources in the resource section and print information about them:

    List<Resource> resources = rsrc.getResources();
    for (Resource r : resources) {
        System.out.println(r);
    }

## More detailed resource section information

If you need very detailed information about the structure of the resource section (like RVAs), get the root of the resource tree instead:

    ResourceDirectoryTable table = rsrc.getResourceTable();

This is the first table in the resource section. It provides access to it's header and data directory entries.

### Resource directory table header

Example how to get some header information. There are two ways. You can get the header map:

    Map<ResourceDirectoryTableKey, StandardEntry> header = table.getHeader();
    long majorVersion = header.get(ResourceDirectoryTableKey.MAJOR_VERSION).value;

Or use the table directly to get the values of a header key:

    long majorVersion = table.getHeaderValue(ResourceDirectoryTableKey.MAJOR_VERSION);

### Resource directory table entries

Each entry of the resource directory table is either a data entry or a subdirectory entry. The data entry is a leave of the tree and provides access to the raw resource bytes. The subdirectory entry links to another resource directory table with its entries.

Fetching all directory table entries:
    
    //get a list of all entries, regardless which subtype
    List<ResourceDirectoryEntry> entries =  table.getTableEntries();
    //get a list of all data entries
    List<DataEntry> dataEntries = table.getDataEntries();
    //get a list of all subdirectory entries
    List<SubDirEntry> subdirEntries = table.getSubDirEntries();