**WGS Pipeline with GATK Variant Calling**

I am going to keep descriptive details of my Bowtie2 + GATK alignment and variant-calling pipeline here. This should provide a reproducible and transparent record of what we're doing. Below is an ordered list of the methods deployed in this pipeline:

1. [FASTQ Splitting by Lane](https://github.com/parasitehunter/gatk_pipeline/wiki/SplittingByLane)
* [BWA_MEM Alignment](https://github.com/parasitehunter/gatk_pipeline/wiki/BWA_MEM)
* [Bowtie2 Alignment](https://github.com/parasitehunter/gatk_pipeline/wiki/Bowtie2)
* [Picard MergeSamFiles](https://github.com/parasitehunter/gatk_pipeline/wiki/MergeSamFiles)
* [Picard MarkDuplicates](https://github.com/parasitehunter/gatk_pipeline/wiki/MarkDuplicates)
* [GATK RealignerTargetCreator](https://github.com/parasitehunter/gatk_pipeline/wiki/RealignerTargetCreator)
* [GATK IndelRealigner](https://github.com/parasitehunter/gatk_pipeline/wiki/IndelRealigner)
* [GATK BaseQualityScoreRecalibration](https://github.com/parasitehunter/gatk_pipeline/wiki/BaseQualityScoreRecalibration)
* [GATK UnifiedGenotyper](https://github.com/parasitehunter/gatk_pipeline/wiki/UnifiedGenotyper)

Also, in developing this pipeline there are multiple steps that we consider, but that don't make the final cut for inclusion. A link to those pages can be found [here](https://github.com/parasitehunter/gatk_pipeline/wiki/Archives).