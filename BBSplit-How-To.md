# BBSplit-guide
I'm learning how to use BBMap and BBSplit to remove predator DNA from HTS data. This is my tutorial for myself.

Note as of March 2020: BBSplit did not increase discovery/detection of rarer diet DNA in my samples. I am not using it for my workflow. In other cases, this may be a very valuable approach to removing something you know to be highly abundant in your dataset. I found that it was very good at removing predator DNA accurately. 

## Installing BBMap to run BBSplit

*this section I gathered from this site: https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/installation-guide/*

Download the most current version of BBMap into an installation folder on your computer:
https://sourceforge.net/projects/bbmap/

You will need Java developer tools downloaded too. I downloaded the .dmg file for macOS from this site:
https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html

After downloading navigate to the download folder:

```
cd (installation parent folder)
```

And unzip the BBMap file:

```
tar -xvzf BBMap_(version).tar.gz
```

To test the installation run ```stats.sh``` against the PhiX reference genome (included in the BBTools download):

```
(installation directory)/stats.sh in=(installation.directory)/resources/phix174_ill.ref.fa.gz
```

This should give you an output about this genome. 

# The basics of BBSplit on unmerged paired-end reads

*Adapted from: http://seqanswers.com/forums/showthread.php?t=41288*

For my samples, I'm using BBSplit to find "contamination" in the form of predator sequences in HTS paired-end reads. BBSplit uses a reference database of sequences of known identity to map sequences in a dataset either to that reference database or not. It then splits your dataset into several output files: one with sequences that mapped to the reference database, and one that didn't (you can also do more than one reference database at a time). This tool is regularly used to find contamination and remove it from sequences before downstream processes. I'm treating predator DNA as "contamination" and doing a similar process. 

To run BBSplit on my computer, I moved the whole BBMap folder to my external hard drive folder - but there is probably a better solution than this to get it to run, just didn't feel like messing with it.

The basic call for BBSplit is 
```
bbsplit.sh in=reads.fq ref=reference_sequences.fa basename=out_%.fq outu=clean.fq int=t
```

```bbsplit.sh``` is the bash script that splits your reads.

```in=``` is the fasta or fastq that you have full of reads that you want to map to either contaminants or not. Will also support zipped fastq.gz files.

```ref=``` is a reference database, which I created from all existing COI/CO1 genes (and genome sequences) for my predator (will have to repeat per predator). I will explain this a bit below.

```basename=``` this is the output file for each set of sequences that will map to reference files. In my case, these files will be "contaminants" (i.e. predators), so this will be the file I don't run through UNOISE. By calling ```out_%.fq``` basename uses the ```%``` symbol to recognize which reference database this file comes from and names it accordingly (more important when there is more than one reference database, but still useful for one, since you don't have to change the name of the basename call every time).

```outu=``` this is the output file of remaining sequences. In my case they are cleaned of "contaminants" (predators) and hopefully ready for UNOISE.

```int=t``` this is interleaved = TRUE. This will be relevant below when we have paired reads in two different files. This command will recognize that these came from the same sample and treat them together, and interleave (combine them). (We will then uncombine them with some other code so that we can merge and clean using the normal UNOISE pipeline with either VSEARCH or USEARCH). 

For paired-end reads, you will have to specify that there are two inputs, and the program will interleave them. Then you can run another line of code to separate them again, if desired. The general code for paired end BBSplit is:

```
bbmap/bbsplit.sh in1=forward.fastq in2=referse.fastq ref=reference_sequences.fasta basename=out_%.fq outu=clean.fq int=t
```
And then you can separate the forward and reverse from this generally with:

```
reformat.sh in=out_%.fq out1=out_%_r1.fq out2=out_%_r2.fq
```

Or if you are targeting the reads that were not refereneced:

```
bbmap/reformat.sh in=clean.fq out1=clean_r1.fq out2=clean_r2.fq
```

**Update 1/29**

You can also run bbsplit on paired end reads and get two outputs without the ```reformat.sh``` command. I was struggling with this command working when I then started doing UNOISE, so altered this a little bit. Instead, I ran code similar to this (see below for full loop) to get paired inputs and paired outputs through BBSplit:

```
 bbsplit.sh ref=reference.fasta in1=sample_R1.fq.gz in2=sample_R2.fq.gz basename=%_sample_R#.fq outu1=sample_R1_cleaned.fq outu2=sample_R2_cleaned.fq int=F
```
```in1 and in2``` are the forward and reverse reads of a sample.

```basename``` outputs a .fq file for the forward and reverse reads of each sample that map to each reference database.

```outu1 and outu2``` output the remaining samples that don't map to the reference database(s). 

```int=F``` tells the program that my files are not interleaved forward and reverse reads. 

## Creating reference sequences (ref= argument)

I downloaded all the sequences for my predator (here, *Heteropoda venatoria*) from GenBank and BOLD in FASTA format and placed them in the same download folder. I concatenated them into one reference fasta file with:

```
cat *.fasta > HEV_ref.fasta
```

(for this code, make sure the file extensions for all of them are .fasta before you concatenate)

I then moved HEV_ref.fasta, my reads.fasta files (raw forward and reverse), and the bbmap directory to the same folder, which for now is: /Volumes/Passport/Dissertation/DNA_Methods_Chapter

**Update 1/29**

On recommendations from Austen, I created a new reference file based on the outputs of my dada2 pipeline on uncleaned samples. I was finding mixed results when using the files from GenBank. This is an R script, and I created both a predator and a prey reference database. (**UPLOAD R SCRIPT**).

## Looping through all my samples with BBSplit and reformat
*I borrowed from the cutadapt loop written here: https://astrobiomike.github.io/amplicon/dada2_workflow_ex*

I removed primers with cutadapt prior to any of the following code chunks since I was worried the primers would alter the matching criteria. I followed the process from AstroBioMike above, and will **UPLOAD SCRIPT HERE** in future. 

Again, I built a custom database of predator and prey ASVs from dada2 output (R_reference_creation folder and predator_ref.fasta and prey_ref.fasta), see above. 

Note: this R code puts a space instead of an enter between the sample name and the sample sequence in the reference database. I fixed this by using find replace in the TextEdit. To get an enter, I just entered a line in a new text file, copied it, and put it in the replace bar after putting a space in the find bar. This worked. 

Now, make sure you are in a working directory with all your samples, the BBMap files, and the reference fasta file. 

Create a list of all your sample names called ```samples``` which the loop will go through to clean out predator "contaminants".

```
ls *_R1*.fastq.gz | cut -f1-2 -d "_" > samples  
```

*note that in this script you may have to change a few things. First, the file extension depending on the file extension of your files. Second, the -f1-2 command says, to cut the first and second portions of this file name and the -d "_" says that the sections of your file names are separated by "_" symbols.***

For my split on 1/29, I ran:

```
ls *.fq.gz | cut -f1-3 -d "_" > samples
```

Then looped through:

```
for sample in $(cat samples)
do

echo "On sample: $sample"

    bbmap/bbsplit.sh ref=predator_ref.fasta,prey_ref.fasta in1=${sample}_R1_trimmed.fq.gz in2=${sample}_R2_trimmed.fq.gz basename=%_${sample}_R#.fq outu1=${sample}_R1_cleaned.fq outu2=${sample}_R2_cleaned.fq ambiguous=best ambiguous2=best int=F

done
```

```ref=``` both a predator and a prey fasta built from dada2 output
```in1 and in2``` primer trimmed paired-end reads
```basename``` a per sample, per paired end read for each reference database. the # indicates that the program should output a separated forward and reverse read.
```outu1 and outu2``` unmapped sequences
```ambiguous and ambiguous2``` tell sequences that are mapped ambiguously between the two references to map to the best match one
```int=F``` tells the script that the files are not interleaved.

*Note that this took many hours to run on my computer on a sample set of ~100, so something to consider for other datasets*

### These are all my failed attempts from 1/23 - 1/29 to get anything to work on this - for reference if I need to revisit them later for kernels of help. 

*May need to consider for future, and things I tried before things worked:*

Trying again with a reference database for the positive fungal controls since all ASVs from above loops mapped to fungal ASVs!

```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in1=${sample}_L001_R1_001.fastq.gz in2=${sample}_L001_R2_001.fastq.gz ref=HEV_ref.fasta,pos_ref.fasta basename=out_%${sample}.fq outu=clean_${sample}.fq int=t

    bbmap/reformat.sh in=clean_${sample}.fq out1=clean_${sample}_R1.fq out2=clean_${sample}_R2.fq

done
```
That did not work either. (1/23)

Playing around with some of the different options for cutoffs of similarity between the database and sample sequences. 

```minratio``` sets the minimum similarity between the reference and your sample. Its default is 0.56, might consider making it higher? (Tried setting at .98 or .99 on 1/23 and this did not work). 
If I get merged reads to work, trying some species-, genus-, or family-level cutoffs from Elbrecht (98, 95, 90%) may be a good direction, but only if I can first get some sorting to happen. 

Tried running reference databases for family-level (Sparassidae) vs. species-level. Also did not work. (1/23)

```ambiguous=toss``` and ```ambiguous2=toss``` seemed promising but I think they are for reads that get matched to two references, rather than to no references. So not sure that will work. (1/23)

Loops I tried (among others) to no avail on 1/23:
```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in1=${sample}_L001_R1_001.fastq.gz in2=${sample}_L001_R2_001.fastq.gz ref=HEV_ref.fasta,pos_ref.fasta basename=out_%${sample}.fq outu=clean_${sample}.fq int=t minratio=0.98 

    bbmap/reformat.sh in=clean_${sample}.fq out1=clean_${sample}_R1.fq out2=clean_${sample}_R2.fq

done
```

May not need to separate the positive controls with the new minratio argument. However, may need to format the minratio argument to be more accurate based on variation in the COI gene - find out how to find gene variation??

```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in1=${sample}_L001_R1_001.fastq.gz in2=${sample}_L001_R2_001.fastq.gz ref=HEV_ref.fasta basename=out_%${sample}.fq outu=clean_${sample}.fq int=t minratio=0.99 ambiguous=toss ambiguous2=toss

    bbmap/reformat.sh in=clean_${sample}.fq out1=clean_${sample}_R1.fq out2=clean_${sample}_R2.fq

done
```

```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in1=${sample}_L001_R1_001.fastq.gz in2=${sample}_L001_R2_001.fastq.gz ref=spar_ref.fasta basename=out_%${sample}.fq outu=clean_${sample}.fq int=t minid=0.98 ambiguous=toss ambiguous2=toss

    bbmap/reformat.sh in=clean_${sample}.fq out1=clean_${sample}_R1.fq out2=clean_${sample}_R2.fq

done
```

Next idea I have: it seems that with a fairly conservative cutoff of ```minratio = 0.99``` I have a file size very similar to my original file size, but still no reads merge. I'm wondering if something is happening with the combining and reseparating of files in this workflow. Perhaps if I merge files first and then run BBSplit - maybe then it will work? I'll try this next. (1/23)

Tried the above with both the standard minratio and a minratio of 0.98. With the standard ratio - everything mapped to predator ASVs. With the 0.98 cutoff I get a little bit more diversity. So this may be the direction to go... Will have to play around a bit more with this soon.

*Ideas after 1/23: Where do I go next? Idea 1: Try to look at variation in the CO1 gene (maybe only among species closely related to my predator on Palmyra - so, all spiders?) and set the threshold here. Idea 2: Put in TWO reference databases - one of predator, one of prey, and set the parameters that let you to have anything that ambiguously maps between these go into its own file - then maybe run the UNOISE pipeline on both the set of sequences that map to everything on Palmyra that isn't my predator and to this ambiguous file (and then on the predator one too just to verify it's all predator ASVs). I've been reluctant to do this because I thought having a reference of what I thought was there would be a bad assumption - but after reading the documentation and learning that it creates a third file that doesn't match to either that you can also work through made me feel better about this. Might consider playing aroudn with the ambiguous2 command a bit, looks like you can have it map to neither, both, or first, and the both option seems like a really good idea for analyzing with UNOISE ambig2=all: Write a copy to the output for each reference to which it maps. Idea 3: Maybe the predator plus one to two other things data is real?? I ran everything with just a couple samples on 1/23 since it would have taken a long time otherwise - I could try what I hacked yesterday on all my samples and see what the outcome is?*

## 1/27
#built a custom database of predator and prey ASVs from dada2 output (R_reference_creation folder and predator_ref.fasta and prey_ref.fasta). 

#merging the paired sequences before running bbsplit AND filtering and removing primers, since I'm guessing this changes the results of the BBSplit merge error ratios, etc.

#the R code puts a space instead of an enter between the sample name and the sample sequence in the reference database. I fixed this by using find replace in the TextEdit. To get an enter, I just entered a line in a new text file, copied it, and put it in the replace bar after putting a space in the find bar. This worked. 

```
ls *.fasta | cut -f1-2 -d "_" > samples  
```
```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in=${sample}_filtered.fasta ref=predator_ref.fasta,prey_ref.fasta basename=out_%${sample}.fq outu=clean_${sample}.fq int=t

done
```
I may consider the ```minid=0.98 ambiguous ambiguous2``` parameters down the road depending on the output.

1/27: Tried the ambiguous=all and ambiguous2=all and this seems to spit too much predator DNA into my prey database, so I changed both to =best, and this seems to perform fairly well, with some predator ASVs still mapping, but more prey. Going to try on all my samples tomorrow.

VSEARCH names everything as ```.filtered.fasta```, and want to change to ```_filtered.fasta``` (seems to work better), to change without command line:

Add all the files to be renamed into a folder.
Select all files, right click mouse and select "Rename x items"
Type ```.filtered``` and replace with ```_filtered```

```
ls *.fasta | cut -f1-2 -d "_" > samples 
```

```
for sample in $(cat samples)
do

    echo "On sample: $sample"
    
    bbmap/bbsplit.sh in=${sample}_filtered.fasta ref=predator_ref.fasta,prey_ref.fasta basename=out_%${sample}.fasta outu=clean_${sample}.fasta int=t ambiguous=best ambiguous2=best

done
```
Try for unmerged so I can run dada2 on cleaned sequences... WTF - may have to run unoise again this way. sigh. 

All my work from today is in bbsplit_test_copy with vsearch output ASVs for both ambigous options in their own folders. Will need to BLAST the predator ASVs tomorrow to see what I get with that file. 

1/29: These two sets of code *seemed* to work on a couple trimmed sample sets. Will try on all now!!

```
ls *.fq.gz | cut -f1-3 -d "_" > samples
```

```
for sample in $(cat samples)
do

echo "On sample: $sample"

    bbmap/bbsplit.sh ref=predator_ref.fasta,prey_ref.fasta in1=${sample}_R1_trimmed.fq.gz in2=${sample}_R2_trimmed.fq.gz basename=%_${sample}_R#.fq outu1=${sample}_R1_cleaned.fq outu2=${sample}_R2_cleaned.fq ambiguous=best ambiguous2=best int=F

done
```

## Next: Go to the VSEARCH Pipeline and see what she does on the cleaned datasets!
A line I wrote on my local computer
Another line from my local computer