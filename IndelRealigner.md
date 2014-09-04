[Link to GATK's indel realigner "best practices".](http://www.broadinstitute.org/gatk//events/2038/GATKwh0-BP-2-Realignment.pdf)  
[Link to `RealignerTargetCreator` manual.](http://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_indels_IndelRealigner.html)

Realignment around indels is one of the primary reasons we use GATK over SAMtools for variant calling. In GATK, this is a two-step process: identifying the regions that need to be realigned ([`RealignerTargetCreator`](https://github.com/parasitehunter/gatk_pipeline/wiki/RealignerTargetCreator)) and actually realigning those regions (`IndelRealigner`).

The RealignerTargetCreator walker identifies regions of "high entropy" in the alignment. This often manifests as SNPs appearing around an indel. Once the reads around the indel are realigned, the SNPs will go away.