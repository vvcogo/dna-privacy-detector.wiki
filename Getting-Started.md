This tutorial explains how to use the **DNA-Privacy Detector** to detecting privacy-sensitive human genomic data.

## Basic Usage
```bash
$ java -cp ".:privacy_detector.jar" privacy_detector.MainDetector <ARGS>
```

where arguments (\<ARGS\>) are:
```
<P> <OPT> <KNOWLEDGE_FILE> <ACID_TYPE> <N> <GENOME_FILE> <GENOME_LINES> <TASKS <THREADS> <WRITE>
```
* **P**: the false positive probability (e.g., 0.000001 for 1 in a million)
* **OPT**: the limits of performance optimization (e.g., 0.2 for 20%)
* **KNOWLEDGE_FILE**: the input file for filling the BloomFilter
* **ACID_TYPE**: the acid type (BP, AA or ALL)
* **N**: the expected number of elements in the knowledge file
* **GENOME_FILE**: the input file for testing
* **GENOME_LINES**: the number of lines in the genome file
* **TASKS**: the number of tasks to be created
* **THREADS**: the number of threads running the test
* **WRITE**: a boolean for writing the output in the respective files (e.g., true)

## A Straightforward Example
Download the latest version of the required Bloom filter:
```bash
$ wget https://github.com/vvcogo/java-longfastbloomfilter/releases/download/v0.2/long_bloomfilter.jar
```

Download the latest version of the dna-privacy-detector:
```bash
$ wget https://github.com/vvcogo/dna-privacy-detector/releases/download/v0.1/privacy_detector.jar
```
Some small knowledge databases can be downloaded from the following address:
```bash
$  wget -q -nd -r -A "*.txt" http://homepages.lasige.di.fc.ul.pt/~vielmo/files/dna-privacy-detector/
```

To a straightforward execution of these samples, run the following commands:
```bash
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_bp.txt BP 100 1000GP_HG00475.txt 10 1 1 false
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_aa.txt AA 100 1000GP_HG00475.txt 10 1 1 false
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_bp.txt ALL 100 1000GP_HG00475.txt 10 1 1 false
```