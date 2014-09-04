**Welcome to my GATK Pipeline**

I am going to keep a record of my main WGS analysis pipeline on this wiki. The goal here is to provide a reproducible and transparent record of my code. Below is an ordered list of the methods deployed in this pipeline:

1. [FASTQ Splitting by Lane](https://github.com/parasitehunter/gatk_pipeline/wiki/SplittingByLane)
* [Bowtie2 Alignment](https://github.com/parasitehunter/gatk_pipeline/wiki/Bowtie2)
* [Picard MergeSamFiles](https://github.com/parasitehunter/gatk_pipeline/wiki/MergeSamFiles)
* [Picard MarkDuplicates](https://github.com/parasitehunter/gatk_pipeline/wiki/MarkDuplicates)
* [GATK RealignerTargetCreator](https://github.com/parasitehunter/gatk_pipeline/wiki/RealignerTargetCreator)
* [GATK IndelRealigner](https://github.com/parasitehunter/gatk_pipeline/wiki/IndelRealigner)
* [GATK UnifiedGenotyper](https://github.com/parasitehunter/gatk_pipeline/wiki/UnifiedGenotyper)