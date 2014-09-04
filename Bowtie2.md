[Link to Bowtie2 manual.](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)

Bowtie2 is the recommended aligner, by our collaborators (JB, DD). It performs rapid alignment to the reference genome, especially when specifying multithread mode. Here are some collected thoughts on the use of Bowtie2 in for our purposes:
* DD recommends running Bowtie2 with default sensitivity settings.
* I recently realized it is possible to create SAM/BAM header information directly using Bowtie2. This will be much cleaner than adding the information later using something like Picard's AddOrReplaceReadGroups. 