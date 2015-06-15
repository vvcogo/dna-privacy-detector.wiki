Download the latest version of the required Bloom filter:
```
$ wget https://github.com/vvcogo/java-longfastbloomfilter/releases/download/v0.2/long_bloomfilter.jar
```

Download the latest version of the privacy-sensitivity detector:
```
$ wget https://github.com/vvcogo/privacy-detector/releases/download/v0.1/privacy_detector.jar
```

Execute the MainDetector class:
```
$ java -cp ".:privacy_detector.jar" privacy_detector.MainDetector
```

The required parameters to execute the detector are:
```
usage: 
	java -cp ".:privacy_detector.jar" privacy_detector.MainDetector <p> <performance_optimization> <input_server_file> <acid_type> <n> <input_client_file> <lines_client> <tasks> <threads> <write>
options:
	p: the false positive probability
	performance_optimization: the limits of performance optimization
	input_server_file: the input file for filling the BloomFilter
	acid_type: the acid type (BP, AA or ALL)
	n: the expected number of elements in server file
	input_client_file: the input file for testing
	lines_client: the number of lines in the client file
	tasks: the number of tasks to be created
	threads: the number of threads running the test
	write: true for writing the output in the respective files
```