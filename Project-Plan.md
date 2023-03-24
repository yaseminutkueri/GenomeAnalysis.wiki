# Project Overview

# Planned Steps

Mandatory analysis:

| **Step**                                 | **Input**                      | **Output**                     | **Software**  | **Command** | **Status** | **Estimated Runtime** |
|:----------------------------------------:|:------------------------------:|:------------------------------:|:-------------:|:-----------:|:----------:|:---------------------:|
| **Genome assembly**                      | PacBio reads (FASTQ)           | FASTQ                          | Canu          |             |            | 4.5 hours             |
| **Assembly evaluation**                  | FASTQ                          | Evaluation report              | Quast         |             |            | 15 minutes            |
| **Structural and functional annotation** | FASTQ                          | Annotated FASTQ                | Prokka        |             |            | 5 minutes             |
| **Synteny comparison**                   |                                |                                |               |             |            |                       |
| **Read quality check before trimming**   | Illumina reads (FASTQ)         | Quality report                 | FastQC        |             |            | 15 minutes            |
| **Read trimming**                        | Illumina reads (FASTQ)         | Trimmed Illumina reads (FASTQ) | Trimmomatic   |             |            | 50 minutes/file       |
| **Read quality check after trimming**    | Illumina reads (FASTQ)         | Quality report                 | FastQC        |             |            | 15 minutes            |
| **RNA-Seq read alignment**               | Trimmed Illumina reads (FASTQ) | SAM > BAM                      | BWA, SAMtools |             |            | 30 minutes            |
| **Differential expression analysis**     | Transcriptomic FASTQ           |                                | HtSeq          |             |            | 2-7 hours             |

Extra analysis:

| **Step**                                             | **Input**                           | **Output**        | **Software** | **Command** | **Status** | **Estimated Runtime** |
|:----------------------------------------------------:|:-----------------------------------:|:-----------------:|:------------:|:-----------:|:----------:|:---------------------:|
| **Genome assembly with Illumina and Nanopore reads** | Trimmed Illumina and Nanopore FASTQ | FASTQ             | Spades       |             |            | 2 hours               |
| **Assembly evaluation**                              | FASTQ                               | Evaluation report | MUMmerplot   |             |            | 5 minutes             |
| **Plasmid identification**                           | FASTQ                               |                   | BLAST        |             |            |                       |
| **SNPs calling**                                     | FASTQ                               | VCF               | BCFtools     |             |            | 90 minutes            |
| **Evaluate antibiotic resistance potential**         |                                     |                   |              |             |            |                       |
| **Identify essential genes for growth**              |                                     |                   |              |             |            |                       |

# Data Management

home/  
|-- raw_data/  
|   |-- illumina_reads/  
|   |   `-- <sample_name>.fastq  
|   |-- pacbio_reads/  
|   |   `-- <sample_name>.fastq
|   |-- nanopore_reads/
|   |   `-- <sample_name>.fastq
|   `-- transcriptomic_reads/
|       `-- <sample_name>.fastq
|-- trimmed_reads/
|   `-- <sample_name>.trimmed.fastq
|-- assembly/
|   |-- pacbio_assembly.fastq
|   `-- illumina_assembly.fastq
|-- alignment/
|   `-- rnaseq_alignment.bam
|-- deg/
|   `-- deg.output
|-- variants/
|   `-- snps.vcf  
|-- quality_checks/
|   `-- quality_check_output.txt
`-- scripts
