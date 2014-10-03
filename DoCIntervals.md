[DepthOfCoverage](https://github.com/christianparobek/gatk_pipeline/wiki/DepthOfCoverage) requires carefully made `-geneList` and `-L` interval files for gene-by-gene coverage analysis. To add a level of complexity, I intend to look at coverage on a gene-by-gene and exon-by-exon basis. Here, I explain how I made these files. 

First, make sure the input `GFF` file is sorted by chromosome and base. To do this, first select all gene-feature entries from the original `GFF` file:

    cat PlasmoDB-10.0_PvivaxSal1.gff | grep Pv_Sal1_chr | grep -v ID=Pv_Sal1_chr | grep -v sequence-region > PvSal1_v10.0.gff

Next, I sorted by chromosome and base, according to the order of the PvSal1 reference genome. I just did this using a custom sort function in `Excel`. Finally, I used the following code to format the GFF file correctly to produce the necessary RefSeq and interval files.

    ##Make gene-by-gene RefSeq file
    cat PvSal1_v10.0.gff | grep "Pv_Sal1_chr" | grep "gene" | awk 'BEGIN { OFS = "\t" } {print "NA", substr($9,4,10), $1, $7, $4, $5, $4, $5, "1", $4",", $5",", "0", substr($9,4,10), "unk", "unk", "1,"}' > PvSal1_v10.0_genes.refseq

    ##Make gene-by-gene Intervals file
    cat PvSal1_v10.0.gff | grep "Pv_Sal1_chr" | grep "gene" | awk 'BEGIN { OFS = "\t" } {print $1 ":" $4 "-" $5}' > PvSal1_v10.0_genes.intervals

    ##Make exon-by-exon RefSeq file
    cat PvSal1_v10.0.gff | grep "Pv_Sal1_chr" | grep "exon" | awk 'BEGIN { OFS = "\t" } {print "NA", substr($9,4,17), $1, $7, $4, $5, $4, $5, "1", $4",", $5",", "0", substr($9,4,17), "unk", "unk", "1,"}' > PvSal1_v10.0_exons.refseq

    ##Make exon-by-exon Intervals file
    cat PvSal1_v10.0.gff | grep "Pv_Sal1_chr" | grep "exon" | awk 'BEGIN { OFS = "\t" } {print $1 ":" $4 "-" $5}' > PvSal1_v10.0_exons.intervals

These files have NOT been filtered for the paralogous gene families but they do include genes only on the nuclear chromosomes.