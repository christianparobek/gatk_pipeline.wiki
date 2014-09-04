[Link to Bowtie2 manual.](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)

Bowtie2 is the aligner of choice for our application (eukaryotic small genomes) according to our collaborators (JB and DD). Here is a collection of thoughts on how Bowtie2 should be implimented in our context:
* Discovering that SAM/BAM headers are very important for GATK. Specifically, the @RG line is crucial, and is not included in the SAM header by default. Bowtie2 should be tole explicitly to include the most important components of the @RG line: RGID, RGPL, RGLB, RGSM. 