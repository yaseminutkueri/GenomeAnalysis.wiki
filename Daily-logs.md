### 24/03/2023 - 25/03/2023

* Created and updated Wiki with the project plan.

### 28/03/2023

* Submitted and completed job: FastQC for untrimmed Illumina reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/fastqc_quality_pre.sh) [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/illumina_pre_trimming)
* Submitted and completed job: Canu assembly for PacBio reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/canu_assembly.sh)

### 29/03/2023

* Submitted and completed job: Quast for canu assembly of PacBio reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_canu_assembly.sh) [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/canu_assembly/quast_evaluation)
* Submitted and completed job: Annotating canu assembly of PacBio reads with prokka [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/prokka_assembly_annotation.sh) [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/annotation)

### 10/04/2023

* Submitted and completed job: trimmomatic to trim Illumina reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/illumina_trim.sh)
* Submitted and completed job: FastQC for trimmed Illumina reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/fastqc_quality_post.sh)  [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/illumina_post_trimming)
* Submitted and completed job: Alignment of paired end RNASeq reads to the assembled genome [[assembly indexing script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/index_pacbio_assembly.sh) [[alignment job submitter script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/rna_seq_alignment_job_submitter.sh) [[alignment script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/rna_seq_alignment_pe.sh)
* Submitted and completed job: Differential expression analysis between rich medium and heat-inactivated serum   [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/deg.sh)

### 12/04/2023

* Submitted and completed job: Assembly of Illumina and Nanopore reads with Spades [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/spades_assembly.sh)
* Submitted and completed job: Evaluation of Canu assembly with Mummerplot [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/mummerplot_assembly_evaluation_canu_assembly.sh)[Results](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/canu_assembly/mummerplot_evaluation)

### 13/04/2023

* Submitted and completed job: Quast for spades assembly of Illumina and Nanopore reads [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_spades_assembly.sh) [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/spades_assembly/quast_eval)
* Submitted and completed job: Quast for canu and spades assemblies simultaneously [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/quast_assembly_evaluation_both.sh) [[Results]](https://github.com/yaseminutkueri/GenomeAnalysis/tree/main/quality_checks/quast_both_assemblies)

### 16/04/2023

* Submitted and completed job: Blast the Canu assembly against database created from the reference genome for synteny analysis[[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/blast_synteny_analysis.sh)

### 19/04/2023

* Submitted and completed job: Blast the contigs from the Canu assembly separately against the nt BLAST database for plasmid identification [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/blast_per_contig.sh)

### 25/04/2023

* Updated the quality check scripts with the correct reference genome.
* Wrote the results page with explanations of the obtained graphs.

### 02/05/2023

* Updated the heatmap for differential expression analysis [[script]](https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/scripts/deseq2_analysis.R)
* Finalised results section
