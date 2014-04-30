### Printing a Report

Scan for file anomalies by using the PEFileAnomaly scanner in the tools package. A simple report can be printed as follows:

    File file = new File("filepath");
    boolean coffScanning = true;
    boolean optScanning = true;
    boolean sectionTableScanning = true;
    AnomalyScanner scanner = PEAnomalyScanner.getInstance(file, coffScanning, optScanning, sectionTableScanning);
    System.out.println(scanner.scanReport());

Use the boolean parameters to check or uncheck scanning of certain headers.

### Anomaly Types

Anomalies have four different types:

* wrong values: These are values that violate the PE specification
* deprecated values: These values or characteristics have ben set, but are deprecated
* reserved values: These values or characteristics are reserved and should be zero, but where set nevertheless
* non-default values: These values differ from the standard value. That doesn't mean they are wrong, they just might be unusual.

These types are reflected in the AnomalyType enum.

You can get a description, the anomaly type and the standard entry the anomaly belongs to like follows:

    PEAnomalyScanner scanner = PEAnomalyScanner.getInstance(file, coffScanning, optScanning, sectionTableScanning);
    List<Anomaly> anomalies = scanner.getAnomalies();
    for(Anomaly anomaly: anomalies) {
        System.out.println("Anomaly Type: " + anomaly.getType());
        System.out.println("Entry with anomaly: " + anomaly.standardEntry());
        System.out.println(anomaly.description());
        System.out.println();
    }