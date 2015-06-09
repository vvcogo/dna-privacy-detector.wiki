The steps we perform to obtain the privacy-sensitive sequences from this method are:

* Download all VCF files (\*genotypes.vcf.gz and \*genotypes.vcf.gz.tbi) from the 1000 Genomes project at [ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20110521/](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20110521/) (approx. 142GB).
* Download the human reference genome that was used to create these VCF files at [ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/human_g1k_v37.fasta.gz) (approx. 3GB).
* Extract all vulnerable positions from each VCF file by selecting all rows (SNPs) with allele-frequency smaller than or equal to a specific threshold (1.0 for all SNPs, 0.5 for common SNPs, 0.05 for low-frequency, 0.01 for rare, and 0.001 for very-rare).
* Load the reference to the memory and create s privacy-sensitive sequences for each vulnerable position from previous step, by placing the SNPs together with their neighbors in all possible combinations.
* The resulting file contains one small sequence (s=30) per line, which is provided as input to create the knowledge database in the detection method.

