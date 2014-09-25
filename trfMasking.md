It is important to filter tandem repeats. I used a local instance of [TandemRepeatFinder](http://tandem.bu.edu/trf/trf.html), v4.07b. Turns out this is the same program Derrick used to identify tandem repeats in his _P. falciparum_ genomes. I used the following command-line, run locally on my lab workstation:

    trf407b.linux64 ref.fasta 2 7 7 80 10 50 500 -h -ngs > trf.txt

Derrick used similar parameters for his genomes: `2 7 7 80 10 50 200`.

The output of this can be converted to different formats. 
The following script converts to GATK's ".intervals" format (chr:start-stop), using `bash`'s regex matching:

    # Comment
    while read line
    do
     	if [[ $line =~ @([^ ]+) ]] #match all non-space char after @
    	then
    		chromosome="${BASH_REMATCH[1]}:" # add a colon after chr name
    	elif [[ $line =~ ([0-9]+ [0-9]+) ]]
    	then`  
    		string=$chromosome${BASH_REMATCH[1]}
    		echo "${string// /-}" >> trfExclude.intervals
    	fi
     done < trf.txt