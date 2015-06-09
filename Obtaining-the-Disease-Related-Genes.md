The steps we perform to obtain the privacy-sensitive sequences from this method are:

* Open, in a web browser, the complete list of published disease-related genes from the GeneCards website (available at [http://www.genecards.org/cgi-bin/listdiseasecards.pl?type=full&no_limit=1](http://www.genecards.org/cgi-bin/listdiseasecards.pl?type=full&no_limit=1)).
* Save the page (Ctrl+s) in a file called genes.html.
* Extract only the gene names from this HTML file:
```
$ cat genes.html | grep geneSymbol | cut -f5 -d= | cut -f1 "-d\"" >> gene_names.txt
```
* Convert each gene name into an UniProt identification number. We used the eMADGene, a local version of the MADGene web tool for conversion of gene names and multiple identifier numbers (available at [http://cardioserve.nantes.inserm.fr/mad/madgene/](http://cardioserve.nantes.inserm.fr/mad/madgene/)):
```
$ wget http://cardioserve.nantes.inserm.fr/mad/madgene/emadgene/eMADGene.jar
$ java -jar eMADGene.jar
```
* After obtaining the list of all available UniProt identifier numbers, fetch the amino acid sequence of each gene from Uniprot.
* Split each gene sequence into small entries of 10 amino acids each:

```
$ s=10; for ls in `cat human_genes.fasta | grep -v "^>"`; \
	do i=0; size=`echo $ls | wc -m`; \
	while true; do test $i -lt $(( size - s )) \
	&& echo ${ls:i:s} >> sensitiveGeneSequences.txt \
	|| break; (( i += 1 )); done; done
```
* The resulting file contains one small amino acid sequence (s=10) per line, which is provided as input to create the knowledge database in the detection method.	
