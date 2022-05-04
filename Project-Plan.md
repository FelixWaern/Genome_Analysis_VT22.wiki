# Project Plan

## Project background
The project is based on the article "Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral- Oxidizing Model Species Leptospirillum ferriphilumT" by Christel et al. (2017). They studied the bacteria Leptospirillum ferriphilum and were able to assemble the genome of a certain strain, the DSM 14647T, which hade not been assembled before. They were also able to annotate which revealed several previously undiscovered traits. Moreover, cultures grown in different medium were compared to shed light on the expression levels of certain RNA transcript and proteins under different conditions. 
My goal is similar to that of Christel et al, which is to assemble a complete genome, annotate that genome, and then compare expressions under different conditions. These steps are essentially a replication of the results in the article. However if time allows I could continue the exploration of the L.ferriphilum DSM 14647T genome by trying to identify non-transcribed regions, perform comparative genomics to gain a further understanding of the molecular evolution of the species, or compare genes of intresset which are connected to certain functions. 

## The goals of the project are:

    ● Assemble a complete genome from PacBio reads.

    ● Annotate that genome.

    ● Synteny comparison with other species.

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

### RNA reads quality control

> To check the quality of the raw RNA reads

> Software: FastQC

> Input: RNA reads, FASTQ file.

> Output: Overview of the quality of the data.

> Estimated runtime: 15 min

### Reads preprocessing.

> To remove low-quality base-calls and present adapters in the reads since this can cause problems further down in the analysis. 

> Software: Trimmomatic

> Input: RNA reads.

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
To gain insight into how the focal species relate to other species as well as gain information about synteny of regions of interest between the focal species and other species. 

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
The files and scripts will be named according to their content or function. Script will also be named according to the order of excecution in the pipeline. 
The data is organized according to the repository structure in the GitHub wiki, see [repository structure](https://github.com/FelixWaern/Genome_Analysis_VT22/wiki/Repository-Structure)

