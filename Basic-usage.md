# Example use of apytram

### Using the included example
This example is included in the apytram directory using a nucleotide query **CAN WE USE SOMETHING ELSE?**. It should run in about a dozen seconds.
Code must be executed in the **parent directory** of apytram. Before running this example, [check that all dependencies are verified](https://github.com/CarineRey/apytram/wiki/Dependencies).

```
cd /path/to/apytram/parent/directory/
export OUT="exec_example"
apytram/apytram.py -d $OUT/db/examplefq \
             -dt paired \
             -fq apytram/example/example_db.fastq \
             -q apytram/example/ref_gene.fasta \
             -out $OUT/apytram \
             -log $OUT/apytram.log \
             --plot \
             --plot_ali 
```

### How to get help?
```
/path/to/apytram/apytram.py -h
```

### Simplest use
The query file can contain several sequences but they must be homologous because they will be treated together in a unique run.
```sh
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name
```

### Change the number of threads
```sh
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -threads $nb_threads
```

### Increase the limit time
apytram does not become a new iteration if the limit time given by the -time_max option is attained (7200 seconds by defaut).
```sh
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -time_max X
```

### Access to temporary files
If you use the -tmp option, temporary files will not be deleted at the end of the job.
```sh
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -tmp $tmp_directory_name
```

### Restart a job
If you want to restart a job, you can using the -i_start option only if you have given the -tmp option for the job you want to restart.
```sh
./apytram.py -d $db_name -dt $db_type -fq $fastq_name -q $query_file_name -tmp $tmp_directory_name -i_start X
```

### Database building only
```sh
./apytram.py -d $db_name -t $db_type -fq $fastq_name
```

### Use of the final filter
The reference sequence of a reconstructed sequence is the sequence from the query file which the more homologous to it (according to Exonerate 1 score, see "How does apytram work?").
*    If you want to keep only reconstructed sequences which have a length superior to **X percent** of the reference sequence:
    ```sh
    ./apytram.py -d $db_name -t $db_type -fq $fastq_name -q $query_file_name -flen X
    ```
    
*    If you want to keep only reconstructed sequences which have a identity percentage superior to **Y** with the reference sequence on the length of their alignment:
    ```sh
    ./apytram.py -d $db_name -t $db_type -fq $fastq_name -q $query_file_name -fid Y
    ```
    
*    If you want to keep only reconstructed sequences which align on the reference on a length superior to **Z percent** of the reference sequence:
    ```sh
    ./apytram.py -d $db_name -t $db_type -fq $fastq_name -q $query_file_name -fmal Z
    
    ```
    
*   If you want to combine all these things:
    ```sh
    ./apytram.py -d $db_name -t $db_type -fq $fastq_name -q $query_file_name -flen X -fid Y -fmal Z
    
    ```
