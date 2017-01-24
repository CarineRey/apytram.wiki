# apytram v1.0
## Automated ( PYthon implemented ) Target Restricted Assembly Method

## Contact

Any question or suggestion on the program can be addressed to: carine.rey@ens-lyon.fr

## Preamble

This software is inspired from aTRAM (see References) but was implemented in Python and internal strategies have been designed differently. 


## Why use apytram?

apytram allows the assembly of sequences from RNA-Seq data (paired-end or single-end) using one or more reference homologous sequences. The reference sequences can come from the species of interest or from a different species.

## Quick start

###Installing apytram

To install apytram you need:
*   First: to satisfy some dependencies -->
[See here](https://github.com/CarineRey/apytram/wiki/Installation#dependencies)
*    Second: to download apytram -->
[See here](https://github.com/CarineRey/apytram/wiki/Installation#how-to-get-apytram)

To get a test version of apytram with almost no instalation:
*    Get the apytram docker container [here](How-to-get-a-test-version%3F#dockerhub)

###Simple usage
The "power" of apytram resides in the customability of all parameters to satisfy user needs (for more information, see [Advanced usage](https://github.com/CarineRey/apytram/wiki/Advanced-usage)). However, for impatient users or preliminary tests, here is a command example:

* For a single input file (```$fastq_name```) in **fastq** format containing the reads:
```
apytram.py --database $db_name -dt $db_type -fq $fastq_name -q $query_file_name
```

* For a single input file (```$fasta_name```) in **fasta** format containing the reads:
```
apytram.py --database $db_name -dt $db_type -fa $fasta_name -q $query_file_name
```

with:
* ```$db_type``` being "single" or "paired" for un-stranded data or "RF","FR","R" or "F" for stranded data (see [here](https://github.com/CarineRey/apytram/wiki/Advanced-usage#use-stranded-data) for more details)
* ```$query_file_name``` is a fasta file containing one or more baits that will be used to capture reads before assembly. See below for more details.
* ```$db_name``` is the localization of a BLAST formated read database which will be created by apytram if it do not exist.

Several input files with the same format can be given to apytram. (see [here](https://github.com/CarineRey/apytram/wiki/Advanced-usage#use-several-input-rna-seq-files) for more details)

The run will look like:
```
user@linux:$ apytram.py --database $db_name -dt $db_type -fq $fastq_name -q $query_file_name
[Running in process...]
[Warning messages may print, but they are no error. If real errors appear, the process will stop]
[...]
user@linux:$ 
```

and the output of this command will be 3 files (More options on the output files are specified in the [Output files section](https://github.com/CarineRey/apytram/wiki/Output%20files)):

- A fasta file containing all the assembled sequences

- A fasta file containing the best assembled sequences

- A log file containing run information


*N.B.: The query file must look like this:*

```
>query_sequence1
ATGATATATATTAGAGGAGAGACAGCAGCAGTACTATGA
>query_sequence2
ATGATATATATTAGAGGAGAGACAGCAGCAGTATGA
```
    
It can contain several sequences but they must be homologous because they will be treated together in a unique run. They can be for instance different transcript sequences for the same gene, incomplete coding sequences...

If one of your reference contained a shared domain, all genes which shared this domain will be recruited. It is a logical consequences but it will increase considerably execution time of apytram. To avoid huge run of apytram, a time limit (2 hours) has been set up. This limit can be naturally increase. (see  [Advanced usage](https://github.com/CarineRey/apytram/wiki/Advanced-usage))


## Reference
Allen, JM, DI Huang, QC Cronk, KP Johnson. aTRAM automated target restricted assembly method a fast method for assembling loci across divergent taxa from next-generation sequencing data. (2015) *BMC Bioinformatics*
[Full-text link](http://www.ncbi.nlm.nih.gov/pubmed/25887972)


