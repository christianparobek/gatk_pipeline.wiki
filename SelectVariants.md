Once we have our VCF file we need to filter hypervariable/highly paralogous gene families and tandem repeats. Fortunately, the GATK `SelectVariants` walker is a robust tool that can handle multiple (sometimes poorly formatted) lists of intervals to skip. Here is some generic code for how I am running it (as of 18 Sept 2014):

`java -jar GenomeAnalysisTK.jar -T SelectVariants -R ref.fasta -XL trfExclude.intervals -XL neafseyExclude.intervals --variant sample.vcf -o sample.filtered.vcf`

We decide to filter the hypervariable/highly paralogous gene families using data from Dan Neafsey's [Nature Genetics](http://www.ncbi.nlm.nih.gov/pubmed/22863733) paper, which highlights 6 gene families as particularly polymorphic. These are:
* pvmsp3
* pvfam-c
* pvvir
* pvsera
* pvmsp7
* pvstp

To get the identifiers for these genes, I queried 