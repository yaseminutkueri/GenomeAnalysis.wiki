# Project Overview

The aim of the project is to identify the genes that allow _E. faecium_ to grow in human blood using RNA-Seq and Tn-Seq based on the paper titled "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" by Zhang et. al.

The raw data that is going to be used includes RNA-Seq (Illumina, PacBio, Nanopore) and Tn-Seq reads.
The reference genome used to evaluate the quality of the assemblies was obtained from [EBI](https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus%20faecium[Organism]&cmd=DetailsSearch).

# Planned Steps

Mandatory analysis:

|                 **Step**                 |            **Input**           |           **Output**           |  **Software** |                                                                                                                                                                                      **Command**                                                                                                                                                                                      | **Status** | **Estimated Runtime** | **Planned completion date** |
|:----------------------------------------:|:------------------------------:|:------------------------------:|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:----------:|:---------------------:|:---------------------------:|
|            **Genome assembly**           |      PacBio reads (FASTQ)      |              FASTQ             |      Canu     |                                                                                                                                          canu [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/canu_assembly.sh)                                                                                                                                         |  Completed |       4.5 hours       |          28/03/2023         |
|          **Assembly evaluation**         |              FASTQ             |        Evaluation report       |     Quast     |                                                                                                                                 quast.py  [[canu assembly]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_canu_assembly.sh) [[spades assembly]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_spades_assembly.sh) [[both assemblies]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_both.sh)                                                                                                                              |  Completed |       15 minutes      |          29/03/2023         |
| **Structural and functional annotation** |              FASTQ             |         Annotated FASTQ        |     Prokka    |                                                                                                                                  prokka [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/prokka_assembly_annotation.sh)                                                                                                                                  |  Completed |       5 minutes       |          29/03/2023         |
|          **Synteny comparison**          |                Canu assembly (FASTA)                |                BLAST report                |         BLAST      |              blastn [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/blast_synteny_analysis.sh)                                                                                                                                                                                                                                                                                                                                                                         |      Completed     |             5 minutes          |          16/04/2023         |
|  **Read quality check before trimming**  |     Illumina reads (FASTQ)     |         Quality report         |     FastQC    |                                                                                                                                      fastqc  [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/fastqc_quality_pre.sh)                                                                                                                                     |  Completed |       15 minutes      |          28/03/2023         |
|             **Read trimming**            |     Illumina reads (FASTQ)     | Trimmed Illumina reads (FASTQ) |  Trimmomatic  |                                                                                                                                      trimmomatic  [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/illumina_trim.sh)                                                                                                                                     |  Completed |    50 minutes/file    |          10/04/2023         |
|   **Read quality check after trimming**  |     Illumina reads (FASTQ)     |         Quality report         |     FastQC    |                                                                                                                                      fastqc [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/fastqc_quality_post.sh)                                                                                                                                     |  Completed |       15 minutes      |          10/04/2023         |
|        **RNA-Seq read alignment**        | Trimmed Illumina reads (FASTQ) |            SAM > BAM           | BWA, SAMtools | bwa index, bwa mem, samtools view    [[index script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/index_pacbio_assembly.sh) [[job submitter]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/rna_seq_alignment_job_submitter.sh) [[alignment]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/rna_seq_alignment_pe.sh) |  Completed |       30 minutes      |          10/04/2023         |
|   **Differential expression analysis**   |      Transcriptomic FASTQ      |             TXT of read counts                   |     HtSeq, Deseq2     |             htseq-count   [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/htseq.sh) [[Deseq2 script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/deseq2_analysis.R)                                                                                                                                                                                                                                                                                                                                                                          |      Completed     |       2-7 hours       |          02/05/2023         |

Extra analysis:

|                       **Step**                       |                 **Input**                 |     **Output**    | **Software** | **Command** | **Status** | **Estimated Runtime** | Planned completion date |
|:----------------------------------------------------:|:-----------------------------------------:|:-----------------:|:------------:|:-----------:|:----------:|:---------------------:|:-----------------------:|
| **Genome assembly with Illumina and Nanopore reads** | Trimmed Illumina FASTQ and Nanopore FASTA |       FASTQ       |    Spades    |         spades.py [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/spades_assembly.sh)   |       Completed   |        2 hours        |        12/04/2023       |
|                **Assembly evaluation**               |                   FASTQ                   | Evaluation report |  MUMmerplot  |   mummer, mummerplot     [[canu assembly]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/mummerplot_assembly_evaluation_canu_assembly.sh) [[spades assembly]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/mummerplot_assembly_evaluation_spades_assembly.sh)        | Completed           |       5 minutes       |        12/04/2023       |
|              **Plasmid identification**              |                   FASTQ                   |          BLAST results         |     BLAST    |      blastn [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/blast_per_contig.sh)       |     Completed       |           1 hour per contig            |        19/04/2023       |
|                   **SNPs calling**                   |                                     |               |     |             |            |            |               |
|     **Evaluate antibiotic resistance potential**     |                   Annotation file                        |                   |              |             |            |                       |        11/05/2023       |
|        **Identify essential genes for growth**       |               Annotation file and DESeq results                            |                   |              |             |            |                       |        11/05/2023       |

# Data Management

<pre>
.
├── alignment/
│   └── paired_end/
│       ├── ERR17979*_Serum_aligned.bam
│       ├── ERR17979*_Serum_aligned.bam.bai
│       ├── ERR17979*_BH_aligned.bam
│       └── ERR17979*_BH_aligned.bam.bai
├── annotation/
│   └── pacbio_assembly_anno.*
├── assembly/
│   ├── canu_assembly/
│   │   ├── contig_fastas/
│   │   │   └── tig0000000*.fa
│   │   └── pacbio.contigs.fasta
│   └── spades_assembly/
│       └── contigs.fasta
├── blast_results/
│   ├── blast_results.tsv
│   ├── blast_results.xml
│   └── per_contig/
│       └── contig_*.tsv
├── deg/
│   ├── ERR17979*_Serum_aligned.bam.readcounts.txt
│   └── ERR17979*_BH_aligned.bam.readcounts.txt
├── quality_checks/
│   ├── both_quast/
│   ├── canu_assembly/
│   │   ├── mummerplot_eval/
│   │   └── quast_eval/
│   ├── illumina_fastqc_post/
│   ├── illumina_fastqc_pre/
│   └── spades_assembly/
│       ├── mummerplot_eval/
│       └── quast_eval/
├── raw_data/
│   ├── genomics_data/
│   │   ├── Illumina/ -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/
│   │   ├── Nanopore/ -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/
│   │   └── PacBio/ -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/
│   ├── reference_genome/
│   │   ├── reference.fasta
│   │   └── reference.fasta.*
│   └── transcriptomics_data/
│       ├── RNA-Seq_BH -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH
│       ├── RNA-Seq_Serum -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum
│       ├── Tn-Seq_BHI -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/Tn-Seq_BHI
│       ├── Tn-Seq_HSerum -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/Tn-Seq_HSerum
│       └── Tn-Seq_Serum -> /proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/Tn-Seq_Serum
├── scripts/
│   └── *.sh
├── slurm_messages/
│   ├── *.err
│   └── *.out
└── trimmed_data/
    ├── illumina_trimmed_paired_*.fq.gz
    └── illumina_trimmed_unpaired_*.fq.gz
</pre>
