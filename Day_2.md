# NGS read quality assessment, Transcriptome assembly, and reads mapping

## Data Overview

For this course we will be using the data from this paper : [“Defining the transcriptomic landscape of Candida glabrata by RNA-Seq”.  Linde et al. Nucleic Acids Res. 2015](http://www.ncbi.nlm.nih.gov/pubmed/?term=25586221)

The data exist on this directory:

    $ ls /projects/gf9/SAMPLE_DATA/CandidaRNASEQ/

    100k.wt_37_1-SRX707647-SRR1582649_1.fastq
    100k.wt_37_1-SRX707647-SRR1582649_2.fastq
    100k.wt_37_2-SRX707648-SRR1582650_1.fastq
    100k.wt_37_2-SRX707648-SRR1582650_2.fastq
    100k.wt_37_3-SRX707649-SRR1582651_1.fastq
    100k.wt_37_3-SRX707649-SRR1582651_2.fastq
    100k.wt_GSNO_1-SRX707644-SRR1582646_1.fastq
    100k.wt_GSNO_1-SRX707644-SRR1582646_2.fastq
    100k.wt_GSNO_2-SRX707645-SRR1582647_1.fastq
    100k.wt_GSNO_2-SRX707645-SRR1582647_2.fastq
    100k.wt_GSNO_3-SRX707646-SRR1582648_1.fastq
    100k.wt_GSNO_3-SRX707646-SRR1582648_2.fastq
    100k.wt_ph8_1-SRX707641-SRR1582643_1.fastq
    100k.wt_ph8_1-SRX707641-SRR1582643_2.fastq
    100k.wt_ph8_2-SRX707642-SRR1582644_1.fastq
    100k.wt_ph8_2-SRX707642-SRR1582644_2.fastq
    100k.wt_ph8_3-SRX707643-SRR1582645_1.fastq
    100k.wt_ph8_3-SRX707643-SRR1582645_2.fastq

These are paired-end rna-seq data corresponding to 3 conditions for growing Candida glabrata:  Wildtype (wt), alkaline conditions (ph8) and nitrosative challenge (GSNO).  100k reads were sampled from the original data sets (containing >20M PE reads each).  Each of the three samples has three biological replicates. 

    # copy these fastq files over to your work area.
    $ cd /projects/gf9/${username}
    $ mkdir workspace
    $ cd workspace
    $ cp /projects/gf9/SAMPLE_DATA/CandidaRNASEQ/*fastq .



## Read Quality Assessment

Running FASTQC on the raw reads
# make sure the next command is in one line
$ /projects/gf9/SOFTWARE/FastQC/fastqc 100k.wt_37_1-SRX707647-SRR1582649_1.fastq 100k.wt_37_1-SRX707647-SRR1582649_2.fastq

This generates *.html files containing views into the quality of the reads.  Copy the *.html files over to your computer and view them in a web browser.

Now, try running FASTQC on your own data.  Are there any signs of problems in your own data set that might require attention?

## Quality trimming
In the event that quality trimming is required, we recommend using the Trimmomatic software. According to MacManes (2014), light trimming of reads at or below Phred=5 scores can improve upon the final transcriptome assembly.

Just to get some experience in running Trimmomatic, try executing it on our sample data as follows:

$ java -jar /projects/gf9/SOFTWARE/trinityrnaseq-2.0.6/trinity-plugins/Trimmomatic/trimmomatic.jar PE -threads 4 -phred33 100k.wt_37_1-SRX707647-SRR1582649_1.fastq 100k.wt_37_1-SRX707647-SRR1582649_2.fastq trimmed.left.P.qtrim trimmed.left.U.qtrim trimmed.right.P.qtrim trimmed.right.U.qtrim ILLUMINACLIP:/projects/gf9/SOFTWARE/trinityrnaseq-2.0.6/trinity-plugins/Trimmomatic/adapters/TruSeq3-PE.fa:2:30:10 SLIDINGWINDOW:4:5 LEADING:5 TRAILING:5 MINLEN:25

Using PrefixPair: 'TACACTCTTTCCCTACACGACGCTCTTCCGATCT' and 'GTGACTGGAGTTCAGACGTGTGCTCTTCCGATCT'
ILLUMINACLIP: Using 1 prefix pairs, 0 forward/reverse sequences, 0 forward only sequences, 0 reverse only sequences
Input Read Pairs: 100000 Both Surviving: 95245 (95.24%) Forward Only Surviving: 4188 (4.19%) Reverse Only Surviving: 12 (0.01%) Dropped: 555 (0.56%)
TrimmomaticPE: Completed successfully

Running FASTQC on the quality-trimmed reads
Normally, after quality trimming, you would confirm the improved read quality statistics by running FASTQC on the quality-trimmed reads.  For example:

$ /projects/gf9/SOFTWARE/FastQC/fastqc trimmed.left.P.qtrim trimmed.right.P.qtrim

Note, in the context of running Trinity, it is not necessary that you manually run quality trimming on all of your reads.  Instead, there are options available in Trinity to include automated trimmomatic trimming as shown above (Trinity parameter --trimmomatic).


Resources to examine: 
●	FASTQC website: http://www.bioinformatics.babraham.ac.uk/projects/fastqc/  and manual
●	Trimmomatic website: http://www.usadellab.org/cms/?page=trimmomatic and manual.
●	MacManes (2014) “On the optimal trimming of high-throughput mRNA sequence data.”
○	http://www.ncbi.nlm.nih.gov/pubmed/?term=24567737
○	pdf provided


##  In silico read normalization



## Running Trinity

Run Trinity to assemble a transcriptome.  You’ll want a single transcriptome assembly based on all the reads, so combine all of your reads (combine the left fragments into a single fastq file, and combine all the right fragments into another fastq file).  

$ cat *_1.fastq > ALL.left.fq

$ cat *_2.fastq > ALL.right.fq

# copy over a PBS submission script example for running Trinity to your work area:

$ cp /projects/gf9/EXAMPLE_PBS_SCRIPTS/run_Trinity.pbs .
## add to Trinity command:  
     --trimmomatic # if read quality issues
     --normalize_reads  # if a lot of data
     --no_bowtie  # to make it run faster

Update the line below according to your computing needs
#PBS -l ncpus=6,mem=10G,walltime=48:00:00


# run this on the computing grid:

$ qsub -q R807706 -W group_list=gf9 run_Trinity.pbs 
909400.admin

 # check on the status of your job
$ qstat -u {username}

Job ID          Username Queue    Jobname    SessID NDS TSK Memory Time  S Time
--------------- -------- -------- ---------- ------ --- --- ------ ----- - -----
909400.admin    bjh551   R807706  trinity-as 169997   1   6   10gb 05:00 R 00:02


Now while we wait we will discuss how Trinity actually works, different types of pre-processing one could do with their data and get a better understanding of protocols for downstream analyses.

Discusssion Topics
●	experimental design (replicates, number reads, read length, strand-specificity)
Assembly Quality
	
	-aspects to consider:
		-full-length transcript representation 
-we’ll visit this during the annotation stage
		-representation by the reads (# reads mapped, # proper pairs)
			-we’ll visit this during the abundance estimation stage. 
		-detonate scores (comparing assemblies using same reads)
			-see: http://www.ncbi.nlm.nih.gov/pubmed/25608678
