Even before alignment, we need to make sure that aligning only one read group at a time. In our case, we pooled 48 barcoded whole-genome library preps into a single library, which the sequencing core ran on two lanes. They "conveniently" combined the output of both lanes into a single .fastq file for the R1 reads and a single .fastq file for the R2 reads. We need a way of splitting these combined .fastq files into lane- and sample-specific .fastqs. I found a `bash` script online, which I adapted, here:

> ``for j in `cat filenames.txt` ``  
> `do`  
> `awk 'BEGIN {FS = ":"} {lane=$4 ; print > "lane."lane".fastq" ; for (i = 1; i <= 3; i++) {getline ; print > "lane."lane".fastq"}}' < $j.fastq`  
> `mv lane.1.fastq $j-lane1.fastq`  
> `mv lane.2.fastq $j-lane2.fastq`  
> `done`

Be careful about running this in parallel in the same directory, because files in the process of splitting are generically named "lane.1.fastq" and "lane.2.fastq" before having their specific name appended to the front. For now, I am not skilled enough at `awk` to get around this.