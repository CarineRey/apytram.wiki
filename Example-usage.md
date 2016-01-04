# Example usage of apytram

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


### Output files in this example
