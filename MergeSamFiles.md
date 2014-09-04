[Link to `MergeSamFiles` manual.](http://picard.sourceforge.net/command-line-overview.shtml)

`MergeSamFiles` is a Picard utility that can combine SAM files. For example, if the same library is run on two lanes, reads from the two lanes should be aligned using `Bowtie2` _separately_, then the SAM files can be combined. If reads from different lanes are marked as such, we can account for lane effects later on (for example, if we perform GATK's Base Quality Score Recalibration steps).

In our case, we are pooling 48 barcoded whole-genome library preps into a single library, which the sequencing core is running on two lanes. They "conveniently" combine the output of both lanes into a single .fastq file for the R1 and a single .fastq file for the R2 reads.

SAMtools `merge` also will merge SAM/BAM files. However, this approach can generate a malformed header. SAMtools `merge` keeps the @RG line for only the first of the files to be merged, which can cause problems in downstream GATK steps. Picard `MergeSamFiles`, on the other hand, keeps the multiple @RG lines (multiple @RG lines will appear in the header of the merged file), and GATK remains happy.