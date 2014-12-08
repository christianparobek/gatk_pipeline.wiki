**WGS Pipeline with GATK Variant Calling**

I am going to keep descriptive details of my `BWA-MEM` + `GATK` alignment and variant-calling pipeline here. This should provide a reproducible and transparent record of what we're doing. Below is an ordered list of the methods deployed in this pipeline:

1. [FASTQ Splitting by Lane](https://github.com/parasitehunter/gatk_pipeline/wiki/SplittingByLane)
* [BWA_MEM Alignment](https://github.com/parasitehunter/gatk_pipeline/wiki/BWA_MEM)
* [Picard MergeSamFiles](https://github.com/parasitehunter/gatk_pipeline/wiki/MergeSamFiles)
* [Picard MarkDuplicates](https://github.com/parasitehunter/gatk_pipeline/wiki/MarkDuplicates)
* [GATK RealignerTargetCreator](https://github.com/parasitehunter/gatk_pipeline/wiki/RealignerTargetCreator)
* [GATK IndelRealigner](https://github.com/parasitehunter/gatk_pipeline/wiki/IndelRealigner)
* [GATK UnifiedGenotyper](https://github.com/parasitehunter/gatk_pipeline/wiki/UnifiedGenotyper)
* [GATK SelectVariants](https://github.com/parasitehunter/gatk_pipeline/wiki/SelectVariants)
* [GATK DepthOfCoverage](https://github.com/parasitehunter/gatk_pipeline/wiki/DepthOfCoverage)

Also, in developing this pipeline there are multiple steps that we consider, but that don't make the final cut for inclusion. A link to those pages can be found [here](https://github.com/parasitehunter/gatk_pipeline/wiki/Archives).