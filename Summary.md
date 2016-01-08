# Summary

apytram allows the assembly of sequences from RNA-seq data (paired-end or single-end) using one or more reference homologous sequences. The reference sequences can come from the species of interest or from a different species.

For this, the program will need:
- a database: usually your RNA-Seq reads, formatted as a BLAST database (see [Database building section](https://github.com/CarineRey/apytram/wiki/How-does-apytram-work%3F#database-building))
- a query file in fasta format, with the homologous sequence(s) of your gene(s) of interest

A basic run consists in (see [Iterative process section](https://github.com/CarineRey/apytram/wiki/How-does-apytram-work%3F#iterative-process) for more detail):

1. aligning the query sequence(s) on the database

2. keeping the reads that align with the query sequence(s)

3. assembling those reads into contigs

4. using the contigs as the new reference for the next iteration (perform steps 1 to 3 with this new reference: obtention of longer contigs)

5. comparing contigs from iteration 1 and iteration 2

6. deciding if the assembly is better and if it's worth starting a new iteration (see the [Criteria to stop the iterative process section](https://github.com/CarineRey/apytram/wiki/How-does-apytram-work%3F#criteria-to-stop-the-iterative-process))