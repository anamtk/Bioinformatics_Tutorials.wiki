# vsearch-pipeline
This is an introductory VSEARCH merging, trimming, cleaning, and clustering pipeline

VSEARCH is here: 
https://github.com/torognes/vsearch

with the source of this pipeline and code here:
https://github.com/torognes/vsearch/wiki/VSEARCH-pipeline

Data are here: https://github.com/anamtk/Bioinformatics_Tutorials/tree/master/vsearch

**test_sequences**: unzipped forward and reverse fastq raw sequences as I receive them from an Illumina submission for testing this pipeline

**VSEARCH_pipeline**: bash script that calls both vsearch and perl (make sure you have both) to merge, filter, remove chimeras, and cluster OTUs based on a 97% OTU clustering algorithm

**VSEARCH_pipeline_annotated**: an annotated script explaining what the commands do and how to edit details

**map.pl**: PERL script that separates sequences of interest from chimeras and duplicate sequences 

## How to download VSEARCH on a Mac
In a base directory (i.e. /Users/Ana) in the terminal, download the current version of VSEARCH from GitHub
https://github.com/torognes/vsearch

You will use this command replaced with the current version from GitHub:
```
curl -LO https://github.com/torognes/vsearch/releases/download/v2.14.1/vsearch-2.14.1-macos-x86_64.tar.gz
```

and then unzipped this file:
```
tar xzf vsearch-2.14.1-macos-x86_64.tar.gz
```
This file now has a bunch of stuff in it, including a bin folder with the vsearch executable in it. You will need to move this vsearch executable into one of your PATH folders. To see what options you have in your PATH folders enter
```
echo $PATH
```

When asking your computer to run a command from anywhere, these are all the folders it will always look in when trying to find that command.

I am putting vsearch in /usr/local/bin

First, I navigate into the vsearch folder:
```
cd vsearch-2.14.1-macos-x86_64
```

and then into the bin folder from there:
```
cd bin
```

the “vsearch” executable file is in this bin folder (verify by typing "ls"), and I want to move it to my /usr/local/bin folder:
```
#sudo because I need permission to do this and my computer will often ask for a password here
sudo cp vsearch /usr/local/bin
```

Then I went into that folder to make sure it was there:
```
cd usr/local/bin
```

and then:
```
ls
```

The file currently has permission restricted, so to remove that:
```
sudo chmod a+rx vsearch
```

To test this all worked, go back to a base folder (i.e. /Users/Ana) and type in:
```
vsearch 
```

It should give you info on the vsearch program! Now you’re ready to call vsearch from anywhere in your computer!

## Running VSEARCH bash script

Download all the files and make sure they are in the same folder. Unzip the .fastq.gz files and also place them in this folder.

Open terminal and navigate to the folder these files are in:

```
cd [FOLDER]
```

To run the VSEARCH_pipeline script, in your terminal window from this folder enter:

```
bash VSEARCH_pipeline
```

This should run the script, giving you updates and stats as you progress. Additionally, new .fastq and .fasta files should continue to appear in the folder for the sequences as each step is completed in the script. At the end, you will have two important files which you will use to BLAST your samples against your reference databases and that you will use to build any community analyses. These files are:

```
#for BLASTING
all.otus.fasta
```

and

```
#OTU table for community analyses
all.otutab.txt
```
