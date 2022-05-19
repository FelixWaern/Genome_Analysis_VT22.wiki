# Describing the different algorithms and methods used.

## Canu. 

Assemble the genome from PacBio reads with canu with the following paramter settings: 

1. Directory(-d). Where we output our results. I specified our results/canu folder.
2. Assembly-prefix(-p). What the assembly is named. I chose assembled_genome.
3. genomeSize. I chose 2.4m
4. -userGrid. I believe we are able to chose to run the script on other machines or locally which we chose locally by setting False.
5. -maxThreads. How many threads we use, need to be same as number of core. Set as 4
6. -pacbio. What sort of reads we have, which are from pacbio.
7. Our input directory, where we chose the raw data folder with everything ending with .fastq.gz


Result: A assembled genome ready for evaluation.

## Quast. 

Evaluate the assembly. Used the following parameters: 

1. Reference genome (-R). Reference genome to compare to, set as raw_data/reference/OBMB01.fasta 
2. Our genome. Set as our assembled genome from canu. 

Result: Hade issues interpreting the evaluation but lab teacher said it was fine and I could move on with the analysis. 

## prokka. 

Annotate the genome. Used the following parameters:

1. out directory(--outdir) Set as the results/prokka folder.
2. input(--force) Set as all the files ending with contigs.fasta from the assembled genome from canu.

Result: Annotation was succefull conmpletly successfull according to the slurm output. The GFF output file has to have it's nucleotide sequence at the end of it removed however, becuase apparently it doesen't work in future scripts. Learned this from a classmate and it was done locally using notepad.
The resulting file can be used for genomic comparisson.

## blastn. 

Genomic comparisson. Used the following parameters:

1. input genome(-query). The assembled genome from canu ending with contigs.fasta
2. reference genome(-subject) The genome to be compare to. Used genome from https://www.ncbi.nlm.nih.gov/data-hub/genome/GCF_000284315.1/
3. Tabular output format(-outfmt) Set as 6 which means gapopen
4. output file(-out) Set to the result directory and named the file

Results: A tabular comparisson file. The result itself is difficult to interpret so a visualization tool can be used. I used Artemis.

## Artemis.

Artemis is a visualization tool for comparing sequences. I was having issues running it but ended with running a command directly and not through a sent script onto Uppmax. After having loaded bioinfo-tools and artemis this was run:

act /home/fewa6597/genome_analysis/Genome_Analysis_VT22/results/canu/assembled_genome.contigs.fasta /home/fewa6597/genome_analysis/Genome_Analysis_VT22/results/blast/blastn_result.tab /home/fewa6597/genome_analysis/Genome_Analysis_VT22/data/ncbi-genomes-2022-05-11/GCF_000284315.1_ASM28431v1_genomic.fna

act( artemis comparison tool) needs the sequences first then a comparisson file. It will the open a tool on your screen where the comparisson is visualized. I was having issues getting a nice snapshot of the comparisson but the two pictures below should suffice for an explanation. This article: https://academic.oup.com/bioinformatics/article/21/16/3422/216339 provided som explanations.
The first picture shows all the places where the two sequences are similar, red means forwards matches and blue means reverse matches, and the second picture shows how many places that is.

[[https://user-images.githubusercontent.com/98013293/169257418-5dadfc77-a53e-4137-8781-393c8ed01cf7.png]]

[[https://user-images.githubusercontent.com/98013293/169257492-10506f69-5608-4f16-8f90-98f308fbaca5.png]]

Results: A interactive view of the comparisson between the two sequences. The results are discussed in the last section "Discussion".

## FastQC. 

FastQC checks the quality of the reads and provides an easy to understand report. This is done before and after the trimming of the reads. The report produces lots of usefull graphs and statistics, however 3 of them were particularly intressting for me; "Quality sccores across all bases", "Quality score distribution over all sequences", and "Distribution of sequence length over all sequences". They are presented below, first before trimmomatic then after. 

RNA read evaluation. Used the following parameters:

1. Path to reads. Set to the raw_data/RNA_raw_data/*  That is all reads.
2. Number of threads (-t) Set to 4. That is the same number as cores specified.
3. Output (-o). Specifiy the output directory and file name

### Before Trimmomatic

[[https://user-images.githubusercontent.com/98013293/169160553-010d88a1-8ec3-4833-aac1-c66a8137354c.png]]

[[https://user-images.githubusercontent.com/98013293/169160520-1dc4fdfe-b5fc-4c13-a498-9cfcad6b6ff8.png]]

[[https://user-images.githubusercontent.com/98013293/169160585-fab97170-7dce-4681-a687-b24c96ad1085.png]]

### After Trimmomatic

[[https://user-images.githubusercontent.com/98013293/169160978-7bdb72c1-a2db-47a7-819e-8d0c37d4d508.png]]

[[https://user-images.githubusercontent.com/98013293/169161005-e28a25e6-0a47-4dba-a6d0-ef1f708a8472.png]]

[[https://user-images.githubusercontent.com/98013293/169161031-c25045b0-9018-4587-a3ac-e82820715adb.png]]

Results: The analysis and information gained from these graphs will be discussed in the last section "Discussion". 


## Trimmomatic. 

Trim the raw rna reads. Run for each of the raw rna data reads, run as pairs. This is only required for our RNA reads since canu has a built in trimming tool when we pass our DNA reads into it. Used the following parameters:

1. Paired end. PE.
2. -phred33. Not sure what this does but the tutorial used it and it seems to work fine.
3. The path to the data, both of the files since it is paired end.
4. Each of the names for the output files, forward paired & unpaired, and reverse paired & unpaired. 
5. ILLUMINACLIP: set the path to the adapter used.
6. LEADING:3   Remove leading low quality or N bases (below quality 3)
7. TRAILING:3   Remove trailing low quality or N bases (below quality 3)
8. SLIDINGWINDOW:4:15   Scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15
9. MINLEN:40   Drop reads below the 40 bases long 
10. MAXINFO:40:0.5   This parameter specifies the read length which is likely to allow the location of the read within the target sequence to be determined.

Result: See FastQC for trimmomatic results

## bwa. 

Alignment, determine which RNA reads originate from where on the genome. Run bwa each rna read files.  

First used bwa index on my genome. 

For bwa used the following parameters:

1. mem In the paired-end mode, the mem command will infer the read orientation and the insert size distribution from a batch of reads.
2. path to my genome from canu.
3. input path for the forward and reverse trimmed rna reads for the paired ends. 

Pipeline the output into samtools and perform samtools sort. Use with the following parameters.

1. Number of threads(-@) Set to 4 since that is how many cores we use. 
2. Output(-o) Output directory and file name. 

## htseq

Counting the reads for each identified feauture in the genome. Essentially a measurement of the expression. 

First we need to run samtools index on each of the bam files produced by bwa. 

Htseq has a lot of parameters, explination found here; https://htseq.readthedocs.io/en/release_0.11.1/count.html .Run htseq-count with the following parameters: 

1. format(-f) Use bam
2. order(-r) Since we have paired end data our alignment has to be sorted, since we sorted using samtools we need to specify pos
3. stranded(-s) Our data is not from strand specific assays so chose no.
4. type(-t) Feture type, we have CDS since we look for coding dna sequences.
5. id attribute(-i) Used to identify the counts in the output table. We specify ID since there are other types like gene_id
6. input path to all bam files
7. input path the gff file from prokka. Remember it need to be in a format without nucleotide sequences at the end. 
8. Specify output directory and filename

Result: A combined count.txt file for each of the read files, where the feature is the first column and the counts for each of the read files from before are the following columns. These will need to be seperated for the differential expression analysis so that we have one file for each read file where features are in the first column and counts in the second. 

## DESeq2

This is the most important part of the analysis so I will explain a bit more in depth here.

Differential gene expression was done using this guide: http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html

The actual code is written in R and called on from a bash script which was sent to Uppmax. Using the counts from before we can compare the two cultures, contineous and mineral, similarly to the article. 

A p-value of 0.05 is statistically significant which is what I used. The results are presented below, one where log fold change is shrunk to help with visualization and one with the normal result, as well as a count plot for the gene expression levels. We start with the count plot.

[[https://user-images.githubusercontent.com/98013293/169119610-33a807de-691a-423b-96b8-5b49bf9c95a2.png]]

For this feature, IFBECJGK_00343, we see that the contineous culture hade a lot higher expression level compared to the mineral cultures. I was unfortunetly unable to identify what this but it clearly shows how the cultures differ in expression levels. This feature, is just one of the many dots in the plots below where every dot is a feature. 

[[https://user-images.githubusercontent.com/98013293/169157904-800af804-9ccd-421d-8306-798e1bee799e.png]]

[[https://user-images.githubusercontent.com/98013293/169157691-2ed159be-61b8-4e0d-b82f-8fd61f541169.png]]

According to the guide, the estimates are "the estimates are of the logarithmic fold change log2(contineous/mineral)". Which means that if there is no differenece 1/1, then we would get 0 and if contineous has a higher expression rate than mineral then it will be positive and if mineral has a higher expresssion rate then negative. Now, the guide explains that the first plot, res_plot_005, "shows the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples in the DESeqDataSet". Which is our dataset in our case. The blue dots correspond a p-value below 0.05 (Similiar to the guide but with our p-values). "Points which fall out of the window are plotted as open triangles pointing either up or down." 
The guide explains the second plot as the following: "...shrunken log2 fold changes, which remove the noise associated with log2 fold changes from low count genes without requiring arbitrary filtering thresholds."


The results from the lab are discussed in the next section, "Discussion".

## Discussion

### Artemis results:

As the pictures show the two sequences are actually quite different. 158 similar places is a lot lower than what I would have expected from a strain from the same species. Looking closer at the individual lines of however they do have lengths which would correspond to genes which would probably be the conserved regions of important features. This would leave me to believe that there are around 158 essential features for this species. There is no distinct pattern in the similarity except that most sequences that are similar have not been moved very far which is what would be expected.

### FastQC results:

The three different images from the FastQC report shows first that the quality is more even after trimming. That is that the quality does not decrease at for nucleotides at the far end of the sequence. This is common for Illumina sequencing since missmatches proliferate in the sequencing which leads to an exponential decrease in quality. This is why trimming is so important, to have a even quality for all bases. 

The second image shows us how lower mean quality scores have been removed. For example, before trimming there were around 1 million reads with a avarage quality score of 30 (phred score), and afterwards this was more than halved. So the avarge quality per read has increased. 

The last images show us the distribution of sequence lengths over all sequences. We clearly see a drastic change between the two graphs and now we almost only have one length of sequence.

I believe all of these are good signs of the positive effects of trimmings since this has given me less variation in my reads and a overall higher quality of reads. 

### DESeq2 results:

Generally, most features are around 0, which is what we would expect since they are the same species and they would have to express a lot of things just to stay alive, these would be the housekeeping genes. Looking at the two latter plots of the DESeq2 run we clearly see that some features are a lot more expressed in one sample compared to the other however. It would also appear that the contineous culture has a lot more highly expressed genes of statistical significance that are not as present in the other culture compared the other. Otherwise the two cultures are pretty much a mirror of each other, both have some up regulated genes, or possibly down regulated, from these plots it's impossible to determine. 

What these features are however would require furher analysis but if I would continue studying these bacteria I would probably look at the highly expressed features at the top of the graphs for the contineous cultures and try and identify how these are expressed in the mineral culture and what their function is. 

### Overall

From the student manual the main analyses from the article were: 

* De novo assembly of long reads obtained using PacBio sequencing

* Transcriptomics and differential expression analyses of L. ferriphilum grown incontinuous cultures with ferrous iron and in bioleaching cultures containing chalcopyrite, an abundant ferric mineral found in biomining environments.

Overall, the results from this project were similar to those of the article. My goals were the following: 

* Assemble a complete genome. 
* Annotate that genome. 
* Compare the expression under different conditions.

All of these goals and perform synteny comparisson between the assembled genome and a closely related genome has been done succesfully. This shows that under different conditions the bacteria L.ferriphilum DSM 14647T will change it's expression quite drastically depending on it's enviroment. Moreover the project has shown; 

* How a pipeline for these goals can look like.
* How the results from differnt forms of analysis can be interpreted.
* How remote computing for genome analysis can be done.
* How to replicate the results from other studies

## Conclusion

I chose not to answer the all additional questions from the lab manual, however some have been answered just through my discussion or explanation of tools used. Nor have I done the extra analysis. 

Assembling a geneome and then performing all the steps leading up to differntial expression analysis does not neccisarily need to be a difficult task. Sometimes results can be difficult to interpret and the tools can have confusing documentation but with patiance and online resources the actuall steps are not that hard.









