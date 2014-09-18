It is important to filter tandem repeats. I used a local instance of [TandemRepeatFinder](http://tandem.bu.edu/trf/trf.html), v4.07b. Turns out this is the same program Derrick used to identify tandem repeats in his _P. falciparum_ genomes. I used the following command-line, run locally on my lab workstation:

`trf407b.linux64 PlasmoDB-10.0_PvivaxSal1_Genome.fasta 2 7 7 80 10 50 500 -h -ngs > trfFiltering.txt`

Derrick used simialar parameters for his genomes: `2 7 7 80 10 50 200`.