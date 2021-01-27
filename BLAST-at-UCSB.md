# BLAST-at-UCSB
How to BLAST sequences for taxonomic assignment on the UCSB Knot computer cluster

## Things to do before you get started:
1.	Make a Basespace account and get access to your project from lab.  
2.	Download USEARCH -- https://www.drive5.com/usearch/download.html
3.	(or download VSEARCH and follow tutorial! (https://github.com/anamtk/vsearch-pipeline)
4.	Clean and merge with usearch/vsearch.
5.	Download MEGAN -- http://ab.inf.uni-tuebingen.de/software/megan6/
6.	Download Qiime and miniconda (I don’t use these anymore, but in case you want them) -- http://qiime.org/install/install.html
7.	Get access to UCSB knot computer -- https://csc.cnsi.ucsb.edu/ 
8.	Download Pulse Secure – Austen can share this. (for off-campus access)

### Useful commands in terminal
*to rename something*
```
mv [original name] [new name]
```
*to print current directory:*
```
pwd
```
*go up one level in the directory:*
```
cd .. 
```
*repeat a command:*
```
Up Arrow + Enter
```
*print what is in your current directory*
```
ls
```
*copy something to a new location*
```
scp [file name] [new directory]
```

### 1.	Log into Knot:
(Quick start guide https://csc.cnsi.ucsb.edu/docs/getting-started)
Off campus – use Pulse Secure login (program and will ask for my UCSB username and password)

In terminal, type:
```
ssh [username]@knot.cnsi.ucsb.edu
```
You will be prompted for password, it is UCSB account password

### 2.	Locate and rename .fasta file to send to Knot: 
Use the [all_OTUs].fa file from the clean up

Rename .fa to .fasta by right clicking, and selecting “Information”. You should get a prompt to confirm you want to change .fa to .fasta. If you don’t get the prompt, it has not changed. 

Move the file to the desktop. 

### 3.	Move the file from local drive to the Knot:
Open a new terminal window in local drive.

In the local drive terminal window type:
```
scp [input_file_here] [username]@knot.cnsi.ucsb.edu:
```
Go back to knot terminal window and verify that the file moved by typing: 
```
ls
```
You should see the .fasta file

### 4.	Download files from NCBI for blasting:
(You will have to re-download every 6 months or so, as the NCBI database gets updated every 6 months.)

Create a new directory in the Knot where your NCBI downloaded sequences will live. Label directory by download date, since GenBank is updated from time to time:
```
mkdir [name of directory]
```
To make sure the directory was created: 
```
ls 
```
Navigate into this directory 

```
cd [name of directory]
```

Pull all nucleotide fields from NCBI and GenBank:
```
wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.**.tar.gz
```
To make sure these folders got downloaded (this will take a while):
```
ls
```
The folders should appear as a series of red zipped folders. 

Unzip the folders with this command: 

```
for f in *.tar.gz; do tar xf "$f"; done
```

### 5.	Make a BLAST program folder (one time only):

Create a new directory in the same Knot folder:

```
mkdir BLAST_271
```

Download the blast program into that directory (just once, but check for updates maybe):

```
wget ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.7.1+-x64-linux.tar.gz
```

Unpack it using:

```
for f in *.tar.gz; do tar xf "$f"; done
```

Get out of that directory:

```
cd .. 
```

6.	Make an executables folder in knot directory and transfer BLAST executables into this folder (one time only):

You should already be in the primary Knot directory. Check with:

```
pwd 
```

In this directory, make a folder for executables:

```
mkdir bin
```

For the next few steps you will be moving a set of (22) folders manually from the blast bin directory to the bin directory in your primary knot directory. To speed up the process, copy and paste the output of:

```
pwd
```

It will look something like **home/[username]**

Navigate to the BLAST_271 folder:

```
cd BLAST_271
```

Then, navigate into the blue folder with all the program in it:

```
cd ncbi-blast-2.7.1+
```

Finally, navigate into the executables folder in the blast folder

```
cd bin
```

There are ~22 folders in this bin folder that need to get moved to the base bin folder in the Knot directory. To do this, for each folder, type:

```
mv [folder name] /home/[username]/bin
```

Exit the blast directory by repeating the following two lines of code until you get to your base Knot directory again

```
cd ..
pwd
```

Now, check that the BLAST commands we need (here, blastn) are in the base directory:

```
blastn $
```

This command should show a list of commands and things that make it clear that blastn is in the base directory folder. 

### 7.	Setting up a job for the Knot:

To set up the job, open up a GNU screen (from knot terminal) with the following command:

```
nano [job_name].job
```

In the GNU screen that pops up (which is a tool you can also use to submit R scripts to the knot!), enter following with highlighted text specific to the NCBI folder, .fasta file, and desired output .xml name:

```
#!/bin/bash
#PBS -l nodes=1:ppn=12
#PBS -l walltime=10:00:00
#PBS -V
#PBS -m abe
#PBS -M [user ucsb email]

cd $PBS_O_WORKDIR

blastn -db [db_name]/nt -query [unknown_otus].fasta -outfmt 5 -out [output_name].xml -evalue 0.01 -num_threads 12
```


*Code explanation:
#!/bin/bash #start code
#PBS -l nodes=1:ppn=12 #how many cores to allocate to my job (for BLAST this is max)
#PBS -l walltime=10:00:00 #this will have to change depending on samples, tells cluster max time that I want to run it. For larger jobs, 100 hours is plenty (short jobs on website as well)
#PBS -V
#PBS -m abe #this is to do with keeping me notifications
#PBS -M [user ucsb email] #this is where the notifications will come to

cd $PBS_O_WORKDIR

Blastn -db [db_name]/nt -query [unknown_otus].fasta -outfmt 5 -out [output_name].xml -evalue 0.01 -num_threads 12 
#takes input file and ncbi folders, and blasts with the specified .xml output*

Then Exit the GNU screen and save it and get back to knot terminal window (follow instructions for GNU exit at the bottom of the GNU screen).

To make sure the job is now in the Knot directory:

```
ls
```

### 8.	Submitting a job to the Knot:

To submit the job you just created to the Knot cluster, type:

```
qsub [job_name].job
```

You will get a node command back that tells you it is submitted.

To check that it is submitted, and see its progress once it is running:

```
qstat -u [knot_username]
```

To stop a job (if I made a mistake, etc):

```
qdel [job_name].job
```

### 9.	Assigning the reads through MEGAN:

Once the job has been completed in the Knot, move that .xml file to local folder, start in a local folder and type:

```
scp [knot_username]@knot.cnsi.ucsb.edu:[output_file].xml [local_folder]
([knot folder:file name] [local folder])
```

Open MEGAN and close the small pop-up window. 

Navigate to *File → Import from BLAST*.

In the first box (1.), Click on the folder icon on the right, and select your .xml file from the local folder you moved it to. It should self-populate the drop-down options below the first box with some information about it being a BLASTN .xml document. If not, your job likely did not run properly through the Knot. 

On the LCA params tab, you can specify taxonomic parameters, which Austen does not do, and just maintains the defaults. But this is an option to alter output. 

MEGAN will create a .rma6 file in the same directory as the .xml file (this will take some time, so go get some coffee or water!). Once the MEGAN run finishes, you can just reopen this .rma6 file to access the whole MEGAN run rather than re-running the .xml file. 

### 10.	Selecting reads in MEGAN:

Click on a circle (node) in the taxonomic tree. Go to the *Tree → Uncollapse Tree*. (Double swipe up and down to zoom in and out of the cladogram). To select many taxa at and below a specific node for read extraction, click on that node and go to *Select → Subtree*. You can press the Shift key while selecting taxa you don’t want to highlight them. This set of steps will give you a separate read file for each level of classification in the next step. To get a set of reads just at a selected node, just select that node and continue. If you want that selected node and below, when you get the pop-up to extract reads in the next step, select “Include Summarized Reads”. 

To export a specific list of OTUs, go to *File → Extract Reads*. Specify a .txt file. 

Open the resulting .txt file (of the format Taxonomy-reads.txt). Type **Ctrl+F** (or **Command+F**) to get the find and replace banner at the top of the page. Find each > at the beginning of each row and replace it with nothing. 

### 10a. Getting taxonomic paths from MEGAN:
Select Node of interest and Go to *File → Export → Text (CSV) Format*


*Data to export: readName_to_taxonPathPercent
Summed
Comma*

Now this will be a text file which you can import into Excel, R, or other programs.

### 11.	Qiime for raw read abundance in each sample (I no longer use Qiime): 

To activate Qiime:

```
source activate qiime1
```
or
```
source activate qiime2-2018.11
```

For the Qiime steps, you will be creating new output files with each step and feeding them into the next line of code (similar to usearch commands). For raw reads, you will be converting your files into .biom format, then filtering OTUs based on the .txt file you exported from MEGAN, and then converting this back to a text file. For relative abundances, you will be correcting abundances for differences in sampling depth across samples. 

For these steps you will need two files from all processes. 
OTU table from usearch (this was step 7 for me, I renamed to otu_table.txt)
Reads text file from MEGAN (this was the Taxonomy-reads.txt file you exported)

For both these .txt files ensure:
* cell A1 is filled with text
* in both .txts, rows should be OTUs
* in otu_table.txt, columns should be Samples
* Make sure reads.txt file does not have ‘>’ before each read (removal instructions above in 10)

Move both these files into the directory you want to be in on your local disk (I used the Desktop)

In the terminal, move to the directory where these files are now

```
cd /directory/you/want/to/be/in
```

Convert the otu_table.txt (“input1”) file into .biom format:

```
biom convert -i [input1].txt -o [output1].biom --table-type="OTU table" --to-json
```


Filter the OTUs to only include those in MEGAN-specified taxonomy (“txt_file_with_otus_to_KEEP”):

```
filter_otus_from_otu_table.py -i [output1].biom -o [output2].biom -e [txt_file_with_otus_to_KEEP].txt --negate_ids_to_exclude 
``` 

Eliminate OTUs with an abundance of 0 in all samples. (/ -n = 1 keeps singletons):

```
filter_otus_from_otu_table.py -i [output2].biom -o [output3].biom -n 1 
```

Convert the .biom file back to .txt: 

```
biom convert -i [output3].biom -o 08_rawcountstable.txt --to-tsv --header-key taxonomy
```

remember to remove 'taxonomy' column and 'from a biom' row in excel from these two files

To exit the virtual environment:

```
source deactivate
```

### 12.	Qiime and R options for relative read abundances with CSS transformation:

*From Austen:
“The CSS is an abundance-scaled OTU table. You can certainly try it out. This is the place where it'll give you errors if you don't have certain R packages installed in your directory. I tend to use CSS tables for abundance-weighted measures like Bray-Curtis distances or Shannon's diversity. I use the rarefied raw count tables for presence-absence measures like Jaccard or species richness.”
From Ana:
“I could not get the CSS commands to run on my computer without the biom package in R, which has disappeared from the internet. I found an R solution, but feel free to try both approaches!”
*

### 12a. Qiime Normalization Option:
While still in Qiime, you can use this command to get a normalized OUT abundance table (you may have to install some R packages first, or bypass with the R code that follows):

```
normalize_table.py -i [output3].biom -a CSS -o [output4].biom
```

Convert .biom to .txt file: 

```
biom convert -i [output4].biom -o 08_CSStable.txt --to-tsv --header-key taxonomy
```

remember to remove 'taxonomy' column and 'from a biom' row in excel from these two files

To exit the virtual environment:

```
source deactivate
```

### 12b. R Normalization Option:
(Adapted from https://forum.qiime2.org/t/css-normalization-of-sequence-counts-with-metagenomeseq-in-r/4288 and 
http://geoffreyzahn.com/getting-your-otu-table-into-r/)

*This section needs to be checked that it is equivalent to above CSS transformation. The adjustment will be in the log transformation (I think), but since I no longer normalize this way I haven't updated these sections*

```
library(biomformat)
libriary(metagenomeSeq)

setwd() #get to folder with .biom output table

file_path <- "[directory]/[qiime output 3].biom" #set a file path for the biom file

dat <- read_biom(file_path) #this reads the biom file into dat object

otu_matrix <- as.matrix(biom_data(dat)) #turns this into a matrix

otu_MR <- newMRexperiment(otu_matrix) #turns matrix into a MRexperiment object needed for normalization step

p <- cumNormStatFast(otu_MR) #this finds a normalization factor for each sample
p #prints this factor (mine said it used default?)
MGS <- cumNorm(otu_MR, p =p) #this finds a per sample normalizing value
MGS #print to see what this is

normFactors(MGS) #this normalizes each sample based on the normalizing factor

normmybiom <- MRcounts(MGS, norm = T) #this converts that back to a matrix so you can use and view it

You will need to log2 transform these values to match the Qiime CSS output, and remove infinites caused by 0 values:

normmybiom <- log2(normmybiom)

normmybiom[is.infinite(normmybiom)] <- 0

Now, you can change the matrix to a dataframe and export as a .csv (if you want. If not, just analyze!) 

normmybiom <- as.data.frame(normmybiom)

write.csv(normmybiom, file = "norm_OTU.csv")
```

### Appendix 1: Alternative to NCBI Database BLAST: Creating your own database from a .fasta file and BLASTing against that database
With inspiration from (http://georg.iba-science.de/makeblastdb.html)

#### Note on this section: After some experimenting, I would *not* recommend creating a custom database for a metabarcoding project (this may be different if you are looking for very specific or small numbers of species). I found that a small database gives many spurious taxonomic matches when I compared it to BLAST and BOLD-derived taxonomies. I initially wanted to create this custom database option because I have access to a set of private sequences on BOLD. I have discovered since then that private sequences are used with the BOLD IDEngine to match unknown sequences to taxonomies. 

You should start with a .fasta file with all the sequences you want to be in your database. You can download a lot of different .fasta files from BOLD or GenBank and then combine them into one larger .fasta with:

```
cat *.fasta > all.fasta #Mac
copy *.fas combinedfile.fas #PC
```

The sequences should be demarcated similar to these examples:
```
>name_sequence1
AGTCGTCCTCT
>name_sequence2
GGTAGTACCTGAAGTA
```
OR
```
>PAL003-17|Eobia bicolor|PAL-0003
AACTTTATATCTGATTTTTGGTGCCTGAGCAGGAATAGTGGGAACTTCTTTAAGACTCCTAA
>PAL004-17|Curinus coeruleus|PAL-0004
AACTTTATATTTTATTTTTGGAATATGAGCAGGAATATTAGGAACTTCCTTAAGAATTTTAATT
```
I downloaded my .fasta file from a series of COI sequences we are submitting to BOLD specific to the Palmyra project. After reading more on this – my plan is to BLAST everything against NCBI first, and then download everything from BOLD that isn’t on NCBI to add to this larger taxonomic assignment.

Move the .fasta file to the folder that contains your BLAST executables (all of mine are on my knot in the base directory ‘bin’ folder. So you just need to move the .fasta file to the base directory, not the bin):

```
scp [input_file_here] [user_name]@knot.cnsi.ucsb.edu: 
```

As long as you have BLAST installed already (see instructions above) the rest of these code lines should work fine!
Make the database from the .fasta file containing the sequences you want to be your database:

```
makeblastdb -in [sequence.fasta] -out [db name] -dbtype 'nucl' -hash_index
```

This command will make a bunch of files in your base directory of the format [db name].nhr, with the last three letters changing. I ended up with 8 files total for my database. 

If your database is fairly small, you can run the blastn command from your computer rather than submitting to the supercomputer (down the line, I may need to figure that portion out, but with smaller samples it worked fine on my computer).

To blast on your computer, enter:

```
blastn -db [db name] -query [otu_file.fasta] -outfmt 5 -out [output_file.xml] -evalue 0.01
```

I left the evalue the same as for submitting via the knot and NCBI database. The ‘-outfmt 5’ command tells blastn to output the file as .xml so you can then import this into MEGAN. 

Then you will get a .xml file that you can move to the local drive (in local terminal window) with:

```
scp [user_name]@knot.cnsi.ucsb.edu:[output_file.xml] [local_folder]
```

For these smaller databases, you can also download BLAST and its functions directly to your computer (similar to how you would download VSEARCH or USEARCH). However, since I already had BLAST in my knot directory, I found it easier for now to just use BLAST through the knot. 