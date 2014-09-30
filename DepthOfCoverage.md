It took me a while to figure out how DepthOfCoverage works. The problem was with figuring out what filetypes ought to be supplied with the `-geneList` and `-L` files. With the help of the friendly folks of the GATK forums, it turns out that `-geneList` should be in the RefSeq format, while `-L` should be in GATK's interval format (chr:start-stop). The tricky part is that the line-item entries in the `-L` file should fall _inside_ the entries in the `-geneList` file. This is in contrast to `-L`'s usual behavior, when I use it to specify entire chromosomes. It also appears that we can use the same start and stop values for the transcript, cds, and exon columns within the RefSeq file, and for the start-stop values of the `-L` ".intervals" file. If we do this, we will lose coverage information wrt 5' and 3' UTRs, as well as introns.

For instruction on how I made the genes and exons interval files, see [this link](https://github.com/christianparobek/gatk_pipeline/wiki/DoCIntervals).

Here is the code I'm currently using (September 2014). Notice that, similar to other GATK walkers, we can specify a list of BAM's as the input file(s):

    java -jar GenomeAnalysisTK.jar \
        -T DepthOfCoverage \
        -R PlasmoDB-10.0_PvivaxSal1_Genome.fasta \
        -I bamnames.list \
        -o coverage/allSamples.cov \
        -geneList allGenes.refseq \
        -L allGenes.intervals \
        -omitBaseOutput \     # removes big by-sample-by-base output file
        --minMappingQuality 20 \
        --minBaseQuality 20

Analysis Approach:  

1. Run `DepthOfCoverage` on all 60 Oddar Meanchey samples to identify which _samples_ should be excluded. Use the "*.cov.sample_summary", which is a per-sample summary of the intervals indicated by `-geneList` and `-L`. I can also use this file to create a graph of coverage by quartile, median, and mean.  
2. Rerun `DepthOfCoverage` on just the samples that pass step one (above). I expect this will be 50+ samples. Alternatively, just exclude those sample entries from my gene-by-gene analysis of the "OM012.cov.sample_gene_summary" file. Somehow need to figure out how to go through this file sample-by-sample and determine if there are any genes which have systematically too little coverage. Remove these genes from future analysis.