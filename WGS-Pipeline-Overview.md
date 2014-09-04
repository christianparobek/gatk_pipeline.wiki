**Welcome to the gatk_pipeline wiki!**

This is the page where I will be documenting the WGS pipeline for my parasite genome alignments. The goal is to be transparent with myself and others about how I am analyzing the data, so that it will be reproducible. Moreover, it would be nice to be able to fork these scripts for use on future projects.

The pipeline will necessarily contain many components. Each of these are documented here, with links to their own page. Pages for each of the individual steps will detail why and how this step is employed, as well as idiosyncrasies and important notes.

* [Bowtie2](https://github.com/parasitehunter/gatk_pipeline/wiki/Bowtie2)
* Picard MergeSamFiles
* Picard MarkDuplicates
* GATK RealignerTargetCreator
* GATK IndelRealigner
* GATK BaseRecalibrator
* GATK UnifiedGenotyper