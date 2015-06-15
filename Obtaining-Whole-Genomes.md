In the following paragraphs, we describe the details about how to obtain the genomes used in the experimental evaluation. 
The steps we perform to obtain the test entries of an entire human genome are:

* Download all VCF files (*genotypes.vcf.gz and *genotypes.vcf.gz.tbi) from the 1000 Genomes project at ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20110521/ (approx. 142GB).
* Download the human reference genome that was used to create these VCF files at ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz (approx. 3GB).
* Create a file with the VCF subset of an individual (e.g. NA19788).
```
$ ID="NA19788"; for FILE in `ls ALL*.gz`; do \
	CHR=`tabix -l $FILE`; tabix -h $FILE $CHR \
	| vcf-subset -c $ID \
	| bgzip > ${ID}_chr{$CHR}.vcf.gz; done
$ vcf-concat ${ID}_chr* | vcf-sort > ${ID}_all_sorted.vcf; 
$ rm -rf ${ID}_chr*;
``` 
* Apply the VCF subset to the human reference genome, in order to create the complete genome of the individual. In our case, we modified a public Python script called vcf2fasta.py (commit b7b3921, available at https://github.com/aihardin/utils/blob/master/vcf2fasta.py). The modifications are: (1) parse phased genotypes instead of unphased, (2) support \<DEL\> in the alternate non-reference alleles, and (3) write the output in a raw format, with 30 nucleotides on each sequence line, instead of FASTA format. Another possibility is to use the vcf-consensus as described in http://www.1000genomes.org/faq/are-there-any-fasta-files-containing-1000-genomes-variants-or-haplotypes. 
* Break the individual genome in small raw sequences with s nucleotides each. This step is only needed if a FASTA file was created in the previous one, which we skipped by modifying the format of the output file in the vcf2fasta.py script.
* The resulting file contains one small raw sequence (s=30) per line, which is provided as input to test the detection method.