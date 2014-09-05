UPDATE: JB thinks that we shouldn't do BQSR at this point. DN's 2012 callset doesn't include the vars, so we'd have to mask those out. Also, our bug has a 10x higher mutation rate than human, so more of the variants that BQSR would call false are actually probably real.

[Link to GATK BQSR "best practices".](http://www.broadinstitute.org/gatk//events/2038/GATKwh0-BP-3-Base_recalibration.pdf)  
[Link to BQSR documentation.](http://gatkforums.broadinstitute.org/discussion/44/base-quality-score-recalibration-bqsr)

Base Quality Score Recalibration (BQSR) modifies base qualities after analyzing covariates that could influence base quality - for example position within the read and dinucleotide identity. 

We are still unsure about using GATK's Base Quality Score Recalibration module. Our primary consern is the need for a list of well-validated variants. Ideally, most of the _real_ variation in our Cambodian population should be described by that list.

I believe having `Rscript` in path is a dependency for the `-plots` flag.