# Output files

## Run information
The name of the log file containing run information can be changed using the ```-log``` option. 
```
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -log $LOG
```


## Output files *per se*

As a result of an apytram run, several output files are written in your working directory. You can specify their name using the ```-out``` option. For instance:

```
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -out $OUTPUT_PREFIX
```

### Default output files

*    `$OUTPUT_PREFIX`**.fasta**: 

     A fasta file containing all reconstructed sequences of the last iteration that pass the final filter.


*    `$OUTPUT_PREFIX`**.best.fasta**:

     A fasta file containing the reconstructed sequences of the last iteration with the best homology scores with the bait sequence (according to exonerate), and that pass the final filter.

### Other output files that might be of interest

*    `$OUTPUT_PREFIX`**.stats.pdf**:
    
    Available if the ```--plot``` option is set. This produces a *.pdf* file containing 2 figures containing global information at each iteration.


*    `$OUTPUT_PREFIX`**.stats.csv**:
      
    Available with the ```--plot``` or ```--stats``` options. This produces a *.csv* file containing the raw data used to draw the figures present in the *.stats.pdf* file


*    `$OUTPUT_PREFIX`**.ali.png**:

      A figure representing the alignment of all reconstructed sequences with the query (only contigs that pass the final filter are shown). White represents a gap, blue a base of the reference, green an identical base of the reference in a reconstructed sequence, red a different base compared with the reference and yellow a base corresponding to a gap in the reference.

*    `$OUTPUT_PREFIX`**.ali.fasta**:

      Alignment that is used to generate the `$OUTPUT_PREFIX`**.ali.png** file.

### More output options for advanced users:

#### Keep temporary files

As apytram runs, it generates temporary files at each iteration that are finally removed, so that the user only have the final result. If ever you would be interested in looking into more detail at what happens at each iteration, you might want to keep these files using the ```-tmp /path/to/my/temporary/files/``` option. 


#### Fasta file with all intermediate results

With the ```--keep_iterations``` option, a fasta file containing the reconstructed sequences after each iteration will be created.

