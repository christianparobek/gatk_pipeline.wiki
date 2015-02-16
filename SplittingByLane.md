####Symbolic Links

Splitting by lanes is DEPRECIATED. Instead, I'm using symbolic links. Since we can't use RG information, there's no need to split the fastq files by RG.... it just takes up double the disc space. Instead, I'm making symlinks for all _P. vivax_ and all _P. falciparum_ samples where the symlinks have the format `<samplename>_<rundate>_<direction>.fastq` (eg. `OM012_2014-07-22_R1.fastq`). Here is the general format of my symLinker files:

    ## To rename and make symlinks to our files
    ## February 16 2015
    runDate=_2014-09-10_
    for name in `ls | grep BiooBarcode`
    do
        echo $name
        ln -s `pwd`/$name /proj/julianog/users/ChristianP/cambodiaWGS/symlinks/"${name/-BiooBarcode*_/$runDate}"
    done

####Lane Splitting
Even before alignment, we need to make sure that aligning only one read group at a time. In our case, we pooled 48 barcoded whole-genome library preps into a single library, which the sequencing core ran on two lanes. They "conveniently" combined the output of both lanes into a single .fastq file for the R1 reads and a single .fastq file for the R2 reads. We need a way of splitting these combined .fastq files into lane- and sample-specific .fastqs. I found a `bash` script online, which I adapted, here:

    for j in `cat filenames.txt`
    do
        awk 'BEGIN {FS = ":"} {lane=$4 ; print > "lane."lane".fastq" ; for (i = 1; i <= 3; i++) {getline ; print "lane."lane".fastq"}}' < $j.fastq
        mv lane.1.fastq $j-lane1.fastq
        mv lane.2.fastq $j-lane2.fastq
    done

Be careful about running this in parallel in the same directory, because files in the process of splitting are generically named "lane.1.fastq" and "lane.2.fastq" before having their specific name appended to the front. For now, I am not skilled enough at `awk` to get around this.