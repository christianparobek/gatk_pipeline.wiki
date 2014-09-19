It is important to filter tandem repeats. I used a local instance of [TandemRepeatFinder](http://tandem.bu.edu/trf/trf.html), v4.07b. Turns out this is the same program Derrick used to identify tandem repeats in his _P. falciparum_ genomes. I used the following command-line, run locally on my lab workstation:

`trf407b.linux64 PlasmoDB-10.0_PvivaxSal1_Genome.fasta 2 7 7 80 10 50 500 -h -ngs > trfFiltering.txt`

Derrick used simialar parameters for his genomes: `2 7 7 80 10 50 200`.

The output of this must be converted to GATK's ".intervals" format (chr:start-stop). I cooked up a converter using `bash`'s regex matching:

`# Christian Parobek
# Started September 18 2014
# Script to convert Tandem Repeat Finder output format
# to GATK's ".intervals" format to use with SelectVariants

while read line
do
	if [[ $line =~ @([^ ]+) ]] #match all characters after @ except for space
	then
		chromosome="${BASH_REMATCH[1]}:" # add a colon on the end of the chromosome name
#		echo $chromosome
#	elif [[ $line =~ ((.+) (.+)) ]]
	elif [[ $line =~ ([0-9]+ [0-9]+) ]]
	then
		string=$chromosome${BASH_REMATCH[1]}
		echo "${string// /-}" >> ngsOutput.txt
	fi
done < ngs.txt`