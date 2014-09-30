DepthOfCoverage requires carefully made `-geneList` and `-L` interval files for gene-by-gene coverage analysis. To add a level of complexity, I intend to look at coverage on a gene-by-gene and exon-by-exon basis. Here, I explain how I made these files.

#### Gene-by-Gene
    cat PlasmoDB-10.0_PvivaxSal1.gff | grep "Pv_Sal1_chr" | grep "exon" > Pv_exons.gff
