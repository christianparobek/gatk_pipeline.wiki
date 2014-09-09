#### Background
We initially tried out the newly released (ca 2013) BWA_MEM because we were loosing >75% of our reads to the MQ=0 filter within GATK. We thought it might be due to funky BT2 mapping qualities (which, in fact, aren't as funky in BT2 compared to BT1). However, when we delved deeper, it turns out that the sample we were analyzing, OM012, had a Pv:human ratio of 25% only, so this loss is in fact expected. In the process we learned that the BT2 and BWA aligners keep unmapped reads in the SAM/BAM file. Samples that are more human-depleted should perform better on this filter.

#### BWA_MEM Justification
Even though BWA_MEM didn't solve our MQ=0 problem, we decided to test it head-to-head against BWA. [According to Heng Li](http://lh3lh3.users.sourceforge.net/download/mem-poster.pdf), end-to-end alignment was developed for and worked well for truly short reads (35bp). With increasing read length, structural variants and large indels can interfere with the end-to-end alignment process. BWA-MEM automatically chooses between end-to-end and local mode to produce the cleanest alignments.

#### BT2 vs BWA_MEM Test: Methods & Results
I aligned OM012 lanes 1 and 2 using either BT2 or BWA_MEM (default settings for both), followed by merging, sorting, deduping, realignment, and SNP-calling, all using Picard/GATK. I first viewed the following alignments in IGV:
* BT2 pre-realignment (post-lane-merge)
* BT2 post-realignment
* BWA pre-realignment (post-lane-merge)
* BWA post-realignment

Visually scanning across the genomes, BT2 consistently seems to miss deletions in the sample (relative to Sal1) that BWA_MEM detects. However, surprisingly, the BT2 VCF has ~50K SNP entries, while the BWA_MEM VCF has ~56K entries (this is just on chr01-14). Upon comparing the two VCF files `vcftools --vcf bt2.vcf --diff bwa_mem.vcf --out compare.txt`, VCFtools found that 43321 SNPs are common to both methods, 7014 SNPs are unique to the BT2 alignment, and 12803 SNPs are unique to the BWA_MEM alignment.

Here are three examples of SNPs unique to BT2: [chr01:124657-70](https://drive.google.com/open?id=0B6__anJuU-rcQktfVUtGbjhLeDQ&authuser=0), [chr01:219061](https://drive.google.com/open?id=0B6__anJuU-rceEJnSld4WEdfZ00&authuser=0), [chr01:400200](https://drive.google.com/file/d/0B6__anJuU-rcZ2ktbHFEem9OTW8/edit?usp=sharing). In many of these and other cases, SNPs crop up around the indel site in the BT2 alignments (even in the realigned BT2 file) but not in the BWA alignments. This seems to be because BWA_MEM does a better job of dealing with the indel (even prior to indel realignment) than BT2.

Of the SNPs unique to BWA, many fall in the sub-telomeric regions ([chr01:2425](https://drive.google.com/open?id=0B6__anJuU-rcSDU2cWdqN1hMWWs&authuser=0)). This one, for example, turns out to be a hypothetical protein. Many BWA-unique variants also fall in the chromosome body. The first two we looked at turned out to be intrachromsomal vir genes ([chr02:71197](https://drive.google.com/open?id=0B6__anJuU-rcTExKTEgtRExlMzQ&authuser=0) and [chr03:918000](https://drive.google.com/open?id=0B6__anJuU-rceEJnSld4WEdfZ00&authuser=0)). Because of the local alignment, BWA seems to align deeper through complex paralogous genes like the virs, creating the opportunity for these BWA-unique variants.

Next, I masked the most complex gene families: _msp3_, _pvfam-c_, _vir_, SERA, _msp7_, _pvstp_. I searched PlasmoDB on 2014-09-08 using the following approaches:

1. Search for "merozoite" and basket all _msp3_- and _msp7_-related hits (n=22).
* Search "SERA" and "serine-repeat" and basket all "serine-repeat" hits(n=13)
* Search "vir" and "variable surface" and basket all "vir", "vir-like", and "vir-related" hits(n=398)
* Search "fam-c" and basket all "fam-c" hits (n=7)
* I cannot figure out what DN meant by "PvSTP" in his paper. However, perhaps it stands for "serine/threonine phosphatase". Search for "serine/threonine" and basket everything with "serine/threonine phosphatase" (n=6). There are actually many more "serine/threonine kinases", but I'm sticking with phosphatases for now.

Next, I excluded all non-chromosomal genes (with contig names AAKM*, n=254), and filtered my VCF against these intervals with GATK's `SelectVariants -XL interval.list`, leaving ~10.8K SNPs for BWA_MEM and 



#### BT2 vs BWA_MEM Test: Discussion
While at first glance it seems that BWA_MEM must be less conservative than BT2 (on the basis of # of SNPs in the VCF), this may not be the case. It seems that BWA_MEM is calls indels more frequently, and as a result calls fewer SNPs. A summary example comparison between BT2 and BWA_MEM is found at [chr4:475000-476000](https://drive.google.com/open?id=0B6__anJuU-rcV0N1LWp4R3NXTE0&authuser=0).

