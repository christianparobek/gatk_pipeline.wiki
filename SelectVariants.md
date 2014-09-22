Once we have our VCF file we need to mask troublesome regions - hypervariable/highly paralogous gene families (from Dan Neafsey's [Nature Genetics](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3432710/figure/F3/) paper) and tandem repeats (determined using [TandemRepeatFinder](http://tandem.bu.edu/trf/trf.html)) - and filter low-quality SNPs. Fortunately, the GATK `SelectVariants` walker is a robust tool that can handle multiple (sometimes poorly formatted) lists of intervals to skip and can use Java regular expressions. Here is some generic code for how I am running this walker (as of 18 Sept 2014):

    java -jar GenomeAnalysisTK.jar \
            -T SelectVariants \
            -R ref.fasta \
            -XL trfExclude.intervals \
            -XL neafseyExclude.intervals \
            --variant sample.vcf \
            -out sample.filtered.vcf

### Region Masking 
See these links for more information about how I performed [hypervariable gene masking](https://github.com/parasitehunter/gatk_pipeline/wiki/virMasking) and [tandem repeat masking](https://github.com/parasitehunter/gatk_pipeline/wiki/trfMasking).

### Quality Filtering 
In their [2012 analysis](http://www.nature.com/nature/journal/v487/n7407/full/nature11174.html) of 227 _P. falciparum_ isolates from around the world, Manske et al. used some well-thought-through filtering criteria for keeping or throwing SNPs, which are described in their [supplement](http://www.nature.com/nature/journal/v487/n7407/extref/nature11174-s1.pdf). Here are my thoughts on how we should be adapting their methods:

1. Rare Allele Filtering -  
2. something else here  