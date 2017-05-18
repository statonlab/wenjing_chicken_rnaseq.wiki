Notes on processing RNASeq data with Wenjing Geng, April and May 2017.

Interactive session on newton:
```
qrsh -l h_vmem=4G -q medium
```
# Raw data
Copied raw data into 
```
/lustre/projects/staton/projects/wenjing_chicken/raw_data
```
Reference genome is in ```/lustre/projects/staton/projects/wenjing_chicken/reference```.


# FastQC and MultiQC
Analysis in 
```
/lustre/projects/staton/projects/wenjing_chicken/analysis/1_qc
```
To run FastQc on a single file:
```
/lustre/projects/staton/software/FastQC-v.5/FastQC/fastqc ../../raw_data/lane8/IC1_S28_L008_R1_001.fastq.gz
```

But we prefer to run them all at once. Put all filenames into a file called filelist.txt. Write a qsub script:
```
#$ -N fastq
#$ -q short*
#$ -t 1-32
#$ -cwd
#$ -S /bin/bash
#$ -l mem=4G

path='/lustre/projects/staton/projects/wenjing_chicken/raw_data/lane8'
INPUT=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt`


echo "/lustre/projects/staton/software/FastQC-v0.11.5/FastQC/fastqc -o . $path/$INPUT"
/lustre/projects/staton/software/FastQC-v0.11.5/FastQC/fastqc -o . $path/$INPUT
```

Submit to newton with
```
qsub fastq.qsh
```

Lets aggregate the FastQC files into one big file:
```
module load python/3.5.1
multiqc .
```

# Mapping

To build the genome index with STAR:
```
/lustre/projects/staton/software/STAR-2.5.3a/STAR \
--runThreadN 10 \
--runMode genomeGenerate \
--genomeDir /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl \
--genomeFastaFiles /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl/Gallus_gallus.Gallus_gallus-5.0.dna.toplevel.fa \
--sjdbOverhang 150 \
--sjdbGTFfile /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl/Gallus_gallus.Gallus_gallus-5.0.88.gtf
```
To run a single library:
```
/lustre/projects/staton/software/STAR-2.5.3a/STAR \
--runMode alignReads \
--runThreadN 20 \
--genomeDir /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl \
--readFilesIn /lustre/projects/staton/projects/wenjing_chicken/raw_data/lane8/IC1_S28_L008_R1_001.fastq.gz  \
/lustre/projects/staton/projects/wenjing_chicken/raw_data/lane8/IC1_S28_L008_R2_001.fastq.gz  \
--readFilesCommand gunzip -c
```
Write a script to do all 16 at once:
```
#$ -N star
#$ -q medium*
#$ -t 1-16
#$ -cwd
#$ -S /bin/bash
#$ -l mem=4G

path='/lustre/projects/staton/projects/wenjing_chicken/raw_data/lane8'

# look up the name of read 1 file and save to variable R1
R1=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt | cut -d' ' -f1`

# look up the name of read 2 file and save to variable R2
R2=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt | cut -d' ' -f2`

# look up the name of base for output file and save to variable BASE
BASE=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt | cut -d' ' -f3`

#echo "$R1 $R2 $BASE"

echo "/lustre/projects/staton/software/STAR-2.5.3a/STAR \
--runMode alignReads \
--runThreadN 20 \
--genomeDir /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl \
--readFilesIn $path/$R1 $path/$R2 \
--readFilesCommand gunzip -c \
--outFileNamePrefix $BASE "

/lustre/projects/staton/software/STAR-2.5.3a/STAR \
--runMode alignReads \
--runThreadN 20 \
--genomeDir /lustre/projects/staton/projects/wenjing_chicken/reference/ensembl \
--readFilesIn $path/$R1 $path/$R2 \
--readFilesCommand gunzip -c \
--outFileNamePrefix $BASE
```

Still need to sort the sam file, new script for that:
```
#$ -N htseq
#$ -q medium*
#$ -t 1-16
#$ -cwd
#$ -S /bin/bash
#$ -l mem=6G

# look up the name of read 1 file and save to variable R1
SAM=`awk 'NR==n' n=$SGE_TASK_ID filelist_sam.txt | cut -d' ' -f1`
BASE=`awk 'NR==n' n=$SGE_TASK_ID filelist_sam.txt | cut -d' ' -f2`


#echo "$SAM"
echo "/lustre/projects/staton/software/samtools-1.3/samtools \
sort \
-m 5G \
-o $BASE.sorted.sam \
-O sam \
$SAM"


/lustre/projects/staton/software/samtools-1.3/samtools \
sort \
-m 5G \
-o $BASE.sorted.sam \
-O sam \
$SAM
```

MultiQC will also recognize STAR files and compile a report:
```
module load python/3.2.1
multiqc
```

To convert sam to bam:
```
/lustre/projects/staton/software/samtools-1.3/samtools view -b -o LT3_S18.sorted.bam LT3_S18.sorted.sam
```

## HTSeq
Script to launch on newton:
```
#$ -N htseq
#$ -q medium*
#$ -t 1-16
#$ -cwd
#$ -S /bin/bash
#$ -l mem=4G

path='/lustre/projects/staton/projects/wenjing_chicken/analysis/2_mapping'

# look up the name of read 1 file and save to variable R1
SAM=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt | cut -d' ' -f1`
BASE=`awk 'NR==n' n=$SGE_TASK_ID filelist.txt | cut -d' ' -f2`

#echo "$SAM"
/lustre/projects/staton/software/htseq-count \
--format=sam \
--stranded=no \
--type=exon \
--idattr=gene_id \
$path/$SAM \
/lustre/projects/staton/projects/wenjing_chicken/reference/ensembl/Gallus_gallus.Gallus_gallus-5.0.88.gtf \
>& $BASE.counts.txt
```