It took me a while to figure out how DepthOfCoverage works. The problem was with figuring out what filetypes ought to be supplied with the `-geneList` and `-L` files. With the help of the friendly folks of the GATK forums, it turns out that `-geneList` should be in the RefSeq format, while `-L` should be in GATK's interval format (chr:start-stop). The tricky part is that the line-item entries in the `-L` file should fall _inside_ the entries in the `-geneList` file. This is in contrast to `-L`'s usual behavior, when I use it to specify entire chromosomes.

Here is the code I'm currently using (September 2014):

    java -jar GenomeAnalysisTK.jar 
        -T DepthOfCoverage 
        -R PlasmoDB-10.0_PvivaxSal1_Genome.fasta 
        -I bamnames.list 
        -o coverage/allSamples.cov 
        -geneList allGenes.refseq 
        -L allGenes.intervals 

Notice that, similar to other GATK walkers, we can specify a list of BAM's as the input file(s).
