Since a short tandem repeat (STR) is a repetition of a small string, the number of different possible combinations is initially equal to the size of the repeated pattern, PS. A read can start with each different letter from the string, which in the case of DYS392 ([TAT]n) creates three possibilities (PS=3) for base sequences, with strings starting with TAT, ATT or TTA.

For s=10, any read with this size matching entirely this entry should be only TATTATTATT, ATTATTATTA, or TTATTATTAT. PS new base sequences are created for each known mutation (the number of mutations is represented by M), which increases the number of base sequences to (M+1)\*PS. Left and right flanking sequences are concatenated with each base sequence, creating all possible combinations, which we call long sequences.
 Each long sequence is composed by a left flanking sequence, a base sequence and a right flanking sequence.
 
There are a total of TLS=FL\*((M+1)\*PS)\*FR long sequences for each STR analyzed, where FL and FR are the number of known left and right flanking sequences, respectively. For each long sequence with size LS, we create LS-s+1 privacy-sensitive sequences with s nucleotides each. The figure illustrates the steps that create the long sequences, and transform them in privacy-sensitive sequences with size 10 (this is a illustrative size, we use s=30 in our experiments).

![](http://homepages.lasige.di.fc.ul.pt/~vielmo/img/dna-privacy-detector/base-flanking.png)
 
We ignore portions of flanking regions that could lead to the creation of a sequence entry to the knowledge database composed only by N characters. This is important for two reasons: (i) a sequence block composed only by N characters will never disclosure private information about individuals, and (ii) almost 10\% of our genome still contains blocks with this letter because sequencing and alignment solutions cannot determine precisely which nucleotides should be placed in that positions. Note that (ii) would lead to an unnecessary increasing of 10\% in the amount of privacy-sensitive sequences.

The steps we perform to obtain the privacy-sensitive sequences from this method are:
* Create a new session in the Tandem Repeats Database (TRDB, available at [https://tandem.bu.edu/cgi-bin/trdb/trdb.exe](https://tandem.bu.edu/cgi-bin/trdb/trdb.exe)) by providing your credentials to it or accessing it as a guest (providing a given validation code). 
* Access the "Sets" page from the main menu.
* Select the project called "Public Database", the set called "Homo Sapiens HG19 (Feb. 2009)", and the subset "Human Chr. Y". 
* Click on "View Repeats". 	
* Add two rules for filtering the results: "Pattern Size" greater than or equal to 2, and "Pattern Size" less than or equal to 6. 	
* Click on "Download". 	
* Select only the following columns: "FlankingLeft50", "ArraySequence", "FlankingRight50". 	
* Select your type of operating system (Windows, Linux, or Mac). 	
* In "Output Options", select ASCII with TAB delimiters and uncheck the "make first row the column heading" option.
* Click on "Download" and save the resulting file on your computer. 	
* Create the long sequences by removing the TAB separators from the file downloaded in the previous step and transforming all characters from lowercase to uppercase. If you are using GNU/Linux, the following command can be used in the bash shell: 
```
$ cat Human\ Chr\ Y.txt | tr -d "\t" | tr '[:lower:]' '[:upper:]' >> longSequences.txt 
```
* Transform each long sequence in privacy-sensitive sequences with size s. If you are using GNU/Linux, the following command can be used in the bash shell:	
```
 $ s=30; for ls in `cat longSequences.txt`; do i=0; size=`echo $ls | wc -m`; while true; do test $i -lt $(( size - s )) && echo ${ls:i:s} >> sensitiveSTRSequences.txt || break; (( i += 1 )); done; done
```
* The resulting file contains one small raw sequence (s=30) per line, which is provided as input to create the knowledge database in the detection method. 