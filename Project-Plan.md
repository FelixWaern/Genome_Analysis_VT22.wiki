# Project Plan

## The goals of the project are:

    ● Assemble a complete genome from PacBio reads.

    ● Annotate that genome.

    ● Synteny comparison with other genomes.

    ● Perform differential expression analysis. 

    ● If possible, perform additional analysis, this could include:

        ● Identify other non-transcribed regions in the genome for example repeats, promoters, etc

        ● Compare complete genome to related species/strains 

        ● Compare specific genes with related species, for example resistance for metalic enviroment, pH regulation, etc



## I want to answer the following questions with this project:

    ● What does the complete genome look like? What genes are located where?

    ● How is the genome structured compared to other similar genomes?

    ● How does the enviroment change the expression of genes?


## Pipeline: 
To answer these questions several different analysis will have to be done. But before the analysis part of the project can be performed several other processing step will have to be performed. All steps planned for the project are listed in order of excecution below.

### Reads preprocessing.

> To remove low-quality base-calls and present adapters in the reads since this can cause problems further down in the analysis. Especially adapters since they are not part of the actual genome. 

> Software: Trimmomatic

> Input: Whole genome shotgun (WGS) sequence data, FASTQ.

> Output: Trimmed reads. 

> Estimated runtime: 15 min per file


### DNA Assembly.

> Assembles the genome based on the reads. 
> Software: Canu

> Input: WGS data. FASTQ or FASTQC

> Output: Assembled sequence, FASTA

> Estimated runtime: 11.5 h

### Assembly evaluation. 

This tests how good an assembly is and we can decide which one to use. Assemblies are not guaranteed to be good.

> Software: Quast

> Input: Assmbled sequence, FASTA.

> Output: Assembly assesment, txt file.

> Estimated runtime: <15 min


### Annotation. 

Annotate the genome. Connect biological information to the elements in the sequence. That is to connect whatever function they may posses to a region. 

> Software: Prokka

> Input: Assembled sequence, FASTA

> Output: Master annotation file, GFF3 format. 

> Estimated runtime: <5 min


### Homology search. 
To gain insight into how the focal species relate to other species as well as gain information about synteny of the genome. 

> Software: blast

> Input: Sequence, fasta

> Output: Comparisson file.

> Estimated runtime: Variable



### Mapping/Alignment.

Determine what reads have originate from what part of the reference genome. 

> Software: BWA

> Input: Reference genome, FASTA. RNA-reads, FASTA.

> Output: Alignment information of sequences that are mapped against the reference sequence. SAM file. 

> Estimated runtime: 5 h


### Read Counting.

How many reads map to certain genomic features. 

> Software: Htseq

> Input: Aligned reads, SAM. Gene model file, GTF format, orgininate from GFF file from before.  

> Output: Annotated and counted sequence file, SAM. Separate text file (htseq-count-info.txt) listing how many reads were not assigned, could not be counted, to low alignment score, could not be aligned, and  hade more than one alignment.

> Estimated runtime: 8 h


### Expression analysis: 
Compare gene expression between samples.

> Software: DESeq2

> Input: Count tables for samples. SAM

> Output: Table of differentially expressed genes, tsv format. Report file, pdf. Summary, txt.

> Estimated runtime: Varaible

### Visualization of the genome.

Certain patterns and information may be more accesible through graphic visualization. Visualization can also help togain a better understanding of the focal species.

> Software: IGV

> Input: Differnt forms of genomic data, SAM or fasta in our case. 

> Output: Visualizaiton of the genome. 

> Estimated runtime: Variable

There are 3 softwares which will require substaintionally longer runtime compared to the other and it is therefore crucial that everything going into those runs is checked carefully beforehand.


Make a flowchart of the process.

## Time frame: 

The time frame for the project is based on the student manual. 

* 29/3. Done with the project plan.
* 19/4 Genome assembly and annotation done. This means having run trimmomatic, canu, quast, & prokka.
* 27/4 Completed comparative genomics. Having run blast.
* 11/5 Completed RNA mapping. Having run BWA, Htseq, DEseq2. 
* 18/5 Completed all analysis, including IGV, and finished the lab. 


## Data types and storage. 
There will mainly be DNA sequence dat and RNA sequence data. This means i will mainly work with different forms of fasta files and SAM file, as well as som gff files. We have 32 gb of storage available, the content of the our data directory is 36 gb but however we will not copy all of it. Becuase we have a limited amount of data storage and the raw data is quite large the saved data from the analysis will have to be managed as to not exceed the capacity. When looking at the pipeline we see that we don't need that many files, however unless old files are removed we risk filling all the storage during the project. 


## Data organization
The data is organized according to the repository structure in the GitHub wiki, see [repository structure](https://github.com/FelixWaern/Genome_Analysis_VT22/wiki/Repository-Structure)

● How will you organize your data? (see “Project Organization”)








•	What are your expectations of your results vs the actual study?
•	Where can you find information about how to use a software etc.
•	What to do when you are stuck, what resources do you have?
•	How, when and where can you contact the teachers? 

•	What kind of bacteria is Leptospirillum ferriphilum, and what is the purpose of studying it? So it is an bacteria which is able to sustain itself purely by iron ions essentially. It is interesting because it does this by breaking up iron-sulphide bonds in ore. This makes the iron dilutable and thus we are able to utilize this as a mining method. It also has some interesting properties when it comes to nitrogen fixation, biofilm creating and interbacterial communication, metal resistance, and pH regulation. 
•	What kind of sequencing data was used for the genome assembly? So they used PacBio, Single-molecule-real-time (SMRT) long read sequences for the assembly, and RNA transcript and proteomic data for the expression analysis-RNA transcript data was obtained with by using transcript protocols and data analysis. Proteomic data was obtained with mass spectrometry using LTQ orbitrap. 
•	How was the assembly curated and annotated? 
•	Can you think of more ways of validating the assembly?
•	What is functional annotation and how was it used in this study?
•	What is read trimming and why is it useful?
•	What is differential expression analysis and what was it used for in this study?
•	Why do they compare gene expression of L. ferriphilum growing in continuous cultures (with Fe2+) versus in bioleaching cultures (containing chalcopyrite)?
•	What were the main results and conclusions of this study?

KEEP GOOD DATA STRUCTURE FROM BEGINNING. Data management plan
Have a daily log