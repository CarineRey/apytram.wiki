#Installing apytram
Installing apytram on Linux has to be done in two steps. As apytram uses different programs, you first have to install those dependencies before installing apytram itself.
## OS requirement
apytram is made for command-line usage. It has been tested on Linux and Mac machine.
### Debian/Ubuntu users
This installation wiki is made for Debian/Ubuntu users. Command can just be copy and paste in your favorite terminal.

### MacOS and CentOS users
As this installation wiki is made for Debian/Ubuntu users, command line must be adapted. In fact, there are only package management program which must be change according to your OS (yum, macports, ...).


## How to get apytram?

### By command line
This way is much faster. The command below will create in your current directory a directory named "apytram":
```sh
git clone https://github.com/CarineRey/apytram.git
```
And you're done! :sunglasses:

(If you don't have ``git``, you can find [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) installation instruction.)
### By downloading
apytram is also available on GitHub [https://github.com/CarineRey/apytram](https://github.com/CarineRey/apytram). Click on the "Download ZIP" button once on that page.

Then, extract the file where you want.

## Check that all dependencies are satisfied

You can easily check if all dependencies are satisfied or which have to be installed by executing the **test_configuration.py** script which is located in the apytram directory.

In the apytram directory type:

``` ./test_configuration.py ```


## Dependencies
 
### Programs 

Note that the programs must be available in the $PATH environment variable. To add a program to the $PATH environment variable, type in your terminal:
```
PATH=/path/to/the/new/program/:$PATH
```

You can install these programs either by manual installation of each of them in following links or via a package management program when available **but you must verify the version.**


*    Trinity >= **v2** (*with its dependencies:* **Samtools = v0.1.19-1**, **Java 1.7** *and Bowtie*)

    [Download Trinity here](https://github.com/trinityrnaseq/trinityrnaseq/releases) (note that you have to set the path to the **folder** containing the Trinity executable, and not to the executable itself; for example ```PATH=/path/to/trinityrnaseq-2.1.1/:$PATH```)

      -  ```sudo apt-get install samtools=0.1.19-1``` or [Download Samtools here](https://sourceforge.net/projects/samtools/files/samtools/0.1.19/)

      -  ```sudo apt-get install bowtie``` or [Download Bowtie here](http://sourceforge.net/projects/bowtie-bio/files/bowtie/)
    
*    Mafft **>= v7**

     ```sudo apt-get install mafft``` or [Download Mafft here](https://mafft.cbrc.jp/alignment/software/) or <a href="http://example.com" target="_blank">http://example.com</a>

*    Exonerate

     ```sudo apt-get install exonerate``` or [Download Exonerate here](https://github.com/nathanweeks/exonerate)

*    BLAST+

    ```sudo apt-get install ncbi-blast+``` or [Download BLAST+ here](http://www.ncbi.nlm.nih.gov/books/NBK52640/#chapter1.Downloading)


### Python libraries

To install Python modules, you can use ```pip``` command and install it by typing: ``` sudo apt-get install python-pip```. Then, install the 2 modules:

*    pandas: type ```sudo pip install pandas```

*    Matplotlib >= 1.13: type ```sudo pip install Matplotlib```
