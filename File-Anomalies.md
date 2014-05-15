Note: Anomaly Scanning is still in heavy development!

### Printing a Report

Scan for file anomalies by using the PEFileAnomaly scanner in the tools package. A simple report can be printed as follows:

    File file = new File("filepath");
    AnomalyScanner scanner = PEAnomalyScanner.getInstance(file);
    System.out.println(scanner.scanReport());

### Anomaly Types

Anomalies have five different types:

* structural anomaly: unusual location, order, number or size of PE structures, e.g. collapsed, overlapping, moved to overlay
* wrong values: These are values that violate the PE specification
* deprecated values: These values or characteristics have ben set, but are deprecated
* reserved values: These values or characteristics are reserved and should be zero, but where set nevertheless
* non-default values: These values differ from the standard value. That doesn't mean they are wrong, they just might be unusual.

These types are reflected in the AnomalyType enum.

You can get a description, the anomaly type and the standard entry the anomaly belongs to like follows:

    PEAnomalyScanner scanner = PEAnomalyScanner.getInstance(file);
    List<Anomaly> anomalies = scanner.getAnomalies();
    for(Anomaly anomaly: anomalies) {
        System.out.println("Anomaly Type: " + anomaly.getType());
        System.out.println("Entry with anomaly: " + anomaly.standardEntry());
        System.out.println(anomaly.description());
        System.out.println();
    }