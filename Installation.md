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

### Python version

apytram is written in python 2.
 
### Programs 

Note that the programs must be available in the $PATH environment variable. To add a program to the $PATH environment variable, type in your terminal:
```
PATH=/path/to/the/new/program/:$PATH
```

You can install these programs either by manual installation of each of them in following links or via a package management program when available **but you must verify the version.**


*    Trinity >= **v2** (*with its dependencies:* **Samtools = v0.1.19-1**, **Java 1.7** *and Bowtie*)

    <a href="https://github.com/trinityrnaseq/trinityrnaseq/releases" target="_blank">Download Trinity here</a> (note that you have to set the path to the **folder** containing the Trinity executable, and not to the executable itself; for example ```PATH=/path/to/trinityrnaseq-2.1.1/:$PATH```)

      -  ```sudo apt-get install samtools=0.1.19-1``` or <a href="https://sourceforge.net/projects/samtools/files/samtools/0.1.19/" target="_blank">Download Samtools here</a>

      -  ```sudo apt-get install bowtie``` or <a href="http://sourceforge.net/projects/bowtie-bio/files/bowtie/" target="_blank">Download Bowtie here</a>
    
*    Mafft **>= v7**

     ```sudo apt-get install mafft``` or <a href="http://mafft.cbrc.jp/alignment/software/" target="_blank">Download Mafft here</a>

*    Exonerate

     ```sudo apt-get install exonerate``` or <a href="https://github.com/nathanweeks/exonerate" target="_blank">Download Exonerate here</a>

*    BLAST+ **2.2.28-2**

    ```sudo apt-get install ncbi-blast+=2.2.28-2``` or <a href="http://www.ncbi.nlm.nih.gov/books/NBK52640/#chapter1.Downloading" target="_blank">Download BLAST+ here</a>


### Python libraries

To install Python modules, you can use ```pip``` command and install it by typing: ``` sudo apt-get install python-pip```. Then, install the 2 modules:

*    pandas: type ```sudo pip install pandas```

*    Matplotlib >= 1.13: type ```sudo pip install Matplotlib```
