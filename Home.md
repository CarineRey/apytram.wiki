# apytram v1.0
## Automated ( PYthon implemented ) Target Restricted Assembly Method

## Contact

carine.rey@ens-lyon.fr

## Preamble

This software is inspired from aTRAM (see References) but was implemented in Python and internal strategies have been designed differently. 


## Why use apytram?

apytram allows assembling sequences from RNA-seq data (paired-end or not) using one or more reference homologous sequences, possibly coming from a different species.

## Quick start

###Installing apytram

*   First: Satisfy dependencies
[See here](https://github.com/CarineRey/apytram/wiki/Dependencies)
*    Second: Download apytram
[see here](https://github.com/CarineRey/apytram/wiki/Get%20apytram)

###Simplest use
The query file can contain several sequences but they must be homologous because they will be treated together in a unique run.
   ```sh
   apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name
   ```


## Reference
Allen, JM, DI Huang, QC Cronk, KP Johnson. 2015. aTRAM automated target restricted assembly method a fast method for assembling loci across divergent taxa from next-generation sequencing data. BMC Bioinformatics 16:98 DOI 10.1186/s12859-015-0515-2