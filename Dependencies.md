#Installing apytram
## Dependencies
### Softwares (Must be available in the $PATH environment variable)

*    Trinity >=v2.1 (Samtools  = v0.19, Java 1.7, bowtie)

     ([Download Trinity here](https://github.com/trinityrnaseq/trinityrnaseq/releases))

     ([Download Samtools here](https://sourceforge.net/projects/samtools/files/samtools/0.1.19/)) 
    
*    Mafft >=v7

     ([Download Mafft here](https://http://mafft.cbrc.jp/alignment/software/))

*    exonerate

     ([Download exonerate here](https://github.com/nathanweeks/exonerate))

*    Blastplus

To add a software to the $PATH environment variable:
```sh
PATH=/path/to/the/software:$PATH
```

You can also install these software via a package management program (e.g. aptitude, synaptic ...) but you must take care at the version.

For example to install exonerate:
```bash
apt-get install exonerate
```
### Python libraries
*    pandas
*    Matplolib >= 1.13