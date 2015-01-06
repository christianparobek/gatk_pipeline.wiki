#### Background
We initially tried out the newly released (ca 2013) BWA_MEM because we were loosing >75% of our reads to the MQ=0 filter within GATK. We thought it might be due to funky BT2 mapping qualities (which, in fact, aren't as funky in BT2 compared to BT1). However, when we delved deeper, it turns out that the sample we were analyzing, OM012, had a Pv:human ratio of 25% only, so this MQ=0 loss is in fact expected. In the process we learned that the BT2 and BWA aligners keep unmapped reads in the SAM/BAM file. Samples that are more human-depleted should perform better on this filter.

#### BWA_MEM Justification
Even though BWA_MEM didn't solve our MQ=0 problem, we decided to test it head-to-head against BT2. [According to Heng Li](http://lh3lh3.users.sourceforge.net/download/mem-poster.pdf), end-to-end alignment was developed for and worked well for truly short reads (35bp). With increasing read length, structural variants and large indels can interfere with the end-to-end alignment process. BWA-MEM automatically chooses between end-to-end and local mode to produce the cleanest alignments.

#### BT2 vs BWA_MEM Test: Methods & Results
I aligned OM012 lanes 1 and 2 using either BT2 or BWA_MEM (default settings for both), followed by merging, sorting, deduping, realignment, and SNP-calling, all using Picard/GATK. I first viewed the following alignments in IGV. For all alignments shown on this page, BT2 SNP calling was done from the BAM making Track 2 and BWA_MEM SNP calling was done from the BAM making Track 4.
* BT2 pre-realignment (post-lane-merge)
* BT2 post-realignment
* BWA pre-realignment (post-lane-merge)
* BWA post-realignment

Visually scanning across the genomes, BT2 (even post-realignment) consistently seems to miss deletions in the sample (relative to Sal1) that BWA_MEM detects, creating all sorts of potentially spurious SNP calls in the BT2 VCF file. However, surprisingly, the BT2 VCF has ~50K SNP entries, while the BWA_MEM VCF has ~56K entries (this is just on chr01-14). Upon comparing the two VCF files `vcftools --vcf bt2.vcf --diff bwa_mem.vcf --out compare.txt`, VCFtools found that 43321 SNPs are common to both methods, 7014 SNPs are unique to the BT2 alignment, and 12803 SNPs are unique to the BWA_MEM alignment.

Here are a couple examples of SNPs unique to BT2: [chr01:124657-70](https://drive.google.com/open?id=0B6__anJuU-rcQktfVUtGbjhLeDQ&authuser=0) and [chr01:219061](https://drive.google.com/open?id=0B6__anJuU-rceEJnSld4WEdfZ00&authuser=0). In these and many other cases, SNPs crop up around the indel site in the BT2 alignments (even in the realigned BT2 file) but not in the BWA alignments. This seems to be because BWA_MEM does a better job of dealing with the indel (even prior to indel realignment) than BT2.

Of the SNPs unique to BWA, many fall in the sub-telomeric regions (for example [chr01:2425](https://drive.google.com/open?id=0B6__anJuU-rcSDU2cWdqN1hMWWs&authuser=0)). This example turns out to be a hypothetical protein. As you can see, it's polymorphic in both BT2 and BWA_MEM tracks, but for some reason the variant is called only in BWA_MEM. Many BWA-unique variants also fall in the chromosome body. The first two we looked at turned out to be intrachromsomal _vir_ genes ([chr02:71197](https://drive.google.com/open?id=0B6__anJuU-rcTExKTEgtRExlMzQ&authuser=0) and [chr03:918000](https://drive.google.com/open?id=0B6__anJuU-rcOUgxNHdfLUxjRWc&authuser=0)). Because of BWA_MEM's ability to align locally, BWA seems to align deeper through complex paralogous genes like the _virs_, creating the opportunity for these BWA-unique variants.

After filtering 6 highly variable gene families from my VCF SNP file ([methods here](https://github.com/parasitehunter/gatk_pipeline/wiki/virFiltering)), there were 38849 SNPs common to both BT2 and BWA_MEM, with 6731 additional variants unique to BT2 and 6439 additional variants unique to BWA.

#### BT2 vs BWA_MEM Test: Discussion
While at first glance it seems that BWA_MEM must be more liberal with SNP calling than BT2 (on the basis of # of SNPs in the original VCF), this is likely not the case. BWA_MEM is calls indels more sensitively (due to its local alignment mode), and as a result calls fewer SNPs around indels (see final [example](https://drive.google.com/open?id=0B6__anJuU-rcV0N1LWp4R3NXTE0&authuser=0). However, local alignment also allows BWA_MEM to pile up reads over highly complex gene families, like the _virs_, creating more opportunity for spurious (?) SNP calling.

#### Moving Forward
From these results, I would propose using BWA_MEM over BT2 as the aligner before the GATK pipeline. One thing to consider is whether we would want to only consider the intersection of variants called by both methods. Another resource for filtering SNPs would be to adapt methods from [Manske's Nature Genetics paper](http://www.nature.com/nature/journal/v487/n7407/extref/nature11174-s1.pdf).

#### Improving Sensitivity through Hypervariable Regions
We realized recently (December 2014) that the default `bwa mem` settings don't allow for coverage through the _pvmsp1_ intervening region, which we know should have coverage. It ends up looking like a deletion in our sample relative to the Sal1 reference because coverage just suddenly drops to zero, or nearly zero. To fix this, we have tried several changes to the `bwa-mem` pipeline:

1. Raise the soft-clipping penalty (`-L`) from default [5] to something like 15 or more. Eric cooked up a helpful Excel-based calculator to determine how many mismatches will be allowed in what size window with what kind of clipping penalty.
2. Increase match bonus (`-A`) from default [1] to 2 or 3. Working with OM312, which is a polyclonal sample based on _pvmsp1_ sequencing, increasing `-A` from 1 to 2 fills in hypervariable regions much better than increasing `-L` from 5 to 45. Increasing `-A` to 3 just looks messy. The best combination for cleanly filling in the _pvmsp1_ hypervariable regions seems to be `-A 2 -L 15`. The fly in the ointment is that this allows short sequences to align that drive big messy-looking coverage spikes.
3. To overcome the short-sequence permissiveness problem, try increasing the `-T` parameter from default [30] to 45, 60, and 75. This is the minimum score for alignment to occur. With `-A 1 -T 30` a perfectly matching 29-base read won't map, but a >29-base read will. When we specify `-A 2` without adjusting `-T`, the minimum permissible alignment length halves. After looking at the data, it seems like `-T 60` is cleaner than `-T 45` and `-T 75` offers no improvement. So we'll go with `-T 60`.

Note that when you mess with parameters in `bwa mem` you have to specify all parameters individually, because apparently they scale with `-A`. That's silly.

#### Can we Detect Multiclonal _pvmsp1_ Hypervariable Regions using Illumina, like we do using Ion Torrent + Nick's Pipeline?
Before we considered using an increased L value, we weren't able to easily detect multiclonality in regions where we knew there should be relatively equal clones by IT sequencing. Now we need to see whether increasing the clip penalty allows us to see polyclonal infections by Illumina sequencing. Pick a polyclonal sample: OM312 has two clones that are both at ~50% by IT.

