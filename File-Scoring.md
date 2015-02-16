The File Scoring feature of PortEx is an indicator for the maliciousness of a file based on statistical information about anomalies.
The higher the score, the more likely you have a malicious file. A negative score means that your file is most probably harmless.

**Note:** This feature is experimental!

You can use the following code to calculate the score:

```
FileScoring scoring = FileScoring.newInstance(new File("myfile.exe"));
System.out.println(scoring.fileScore());

```

Alternatively get a probability:

```
FileScoring scoring = FileScoring.newInstance(new File("myfile.exe"));
System.out.println((scoring.malwareProbability() * 100) + " %");
```