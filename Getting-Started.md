This tutorial explains how to use the **DNA-Privacy Detector** to detecting privacy-sensitive human genomic data.

## Basic Usage
```bash
$ java -cp ".:privacy_detector.jar" privacy_detector.MainDetector <ARGS>
```

where arguments (\<ARGS\>) are:
```
<P> <OPT> <KNOWLEDGE_FILE> <ACID_TYPE> <N> <GENOME_FILE> <GENOME_LINES> <TASKS <THREADS> <WRITE>
```
* **P**: the false positive ratio (e.g., 0.000001 for 1 in a million)
* **OPT**: the limits of performance optimization (e.g., 0.2 for 20%)
* **KNOWLEDGE_FILE**: the input file for filling the BloomFilter
* **ACID_TYPE**: the acid type in the knowledge file (BP, AA, or ALL)
* **N**: the expected number of elements in the knowledge file
* **GENOME_FILE**: the input file for testing
* **GENOME_LINES**: the number of lines in the genome file
* **TASKS**: the number of tasks to be created
* **THREADS**: the number of threads to run the test
* **WRITE**: true for writing the output in the respective files or false to void the output

## A Straightforward Example
Download the latest version of the dna-privacy-detector, the required Bloom filter, and some small knowledge databases with the following commands:
```bash
$ wget https://github.com/vvcogo/dna-privacy-detector/releases/download/v0.1/privacy_detector.jar
$ wget https://github.com/vvcogo/java-longfastbloomfilter/releases/download/v0.2/long_bloomfilter.jar
$ wget -q -nd -r -A "*.txt" http://homepages.lasige.di.fc.ul.pt/~vielmo/files/dna-privacy-detector/
```

Run the following command to execute an experiment with a knowledge database containing:
* only nucleic acids:
```bash
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_bp.txt BP 100 1000GP_HG00475.txt 10 1 1 false
```

* only amino acids:
```bash
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_aa.txt AA 100 1000GP_HG00475.txt 10 1 1 false
```

* both nucleic and amino acids:
```bash
$ java -cp ".:long_bloomfilter.jar:privacy_detector.jar" privacy_detector.MainDetector 0.001 0.2 knowledge_all.txt ALL 100 1000GP_HG00475.txt 10 1 1 false
```

The output from any of these commands contains a header and a line with the corresponding results as presented here:
```
TimeStamp|KnowledgeFile|AcidType|KnowledgeEntries|FalsePositiveRatio|NumHashes|BfSize|InsertTime|InsertOperations|InsertThroughput|GenomeFile|NumThreads|ContainTime|ContainOperations|ContainThroughput|NumSensitive|PercentageSensitive
1.434544510312E12|knowledge_all.txt|ALL|100|0.001|6|1578|0.001|100|100000.0|1000GP_HG00475.txt|1|0.501|10|19.960079840319363|1|0.1
```
where each column is:
* **TimeStamp**: the time when the test started (obtained with System.currentTimeMillis())
* **KnowledgeFile**: the knowledge file passed as argument
* **AcidType**: the acid type in the knowledge database (BP, AA, or ALL)
* **KnowledgeEntries**: the number of entries in the knowledge file
* **FalsePositiveRatio**: the configured false positive ratio
* **NumHashes**: the optimal number of hashes for the Bloom filter
* **BfSize**: the resulting Bloom filter size (in Bytes)
* **InsertTime**: the time spent inserting elements from the knowledge database in the Bloom filter (in ms)
* **InsertOperations**: the number of insert operations in the Bloom filter
* **InsertThroughput**: the throughput achieved when inserting elements in the Bloom filter (in operations/s)
* **GenomeFile**: the input file for testing
* **NumThreads**: the configured number of threads used in the experiment
* **ContainTime**: the time spent checking if the Bloom filter contained the input sequences from the genome (in ms)
* **ContainOperations**: the number of contain operation executed in the test
* **ContainThroughput**: the throughput achieved when testing if the Bloom filter contained the input sequences (in operations/s)
* **NumSensitive**: the number of input sequences considered privacy-sensitive
* **PercentageSensitive**: the percentage of privacy-sensitive sequences in the whole input genome

## Running Real Examples
The next steps to use the **DNA-Privacy Detector** in real scenarios encompass obtaining the complete knowledge databases and the whole genome sequence as explained in the following tutorials:
* [Obtaining the Short Tandem Repeats](https://github.com/vvcogo/privacy-detector/wiki/Obtaining-the-Short-Tandem-Repeats)
* [Obtaining the Disease-Related Genes](https://github.com/vvcogo/privacy-detector/wiki/Obtaining-the-Disease-Related-Genes)
* [Obtaining the Genomic Variations](https://github.com/vvcogo/privacy-detector/wiki/Obtaining-the-Genomic-Variations)
* [Obtaining Whole Genomes](https://github.com/vvcogo/privacy-detector/wiki/Obtaining-Whole-Genomes)