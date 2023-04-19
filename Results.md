# Genomic Data

## FastQC results for Illumina reads before and after trimming

| | Per base sequence quality for read file 1   |  Per base sequence quality for read file 2
|:-------------------------:|:-------------------------:|:-------------------------:|
Pre trimming | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_pre_trimming/quality_across_bases_1.png" width="350" height="300">  | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_pre_trimming/quality_across_bases_2.png" width="350" height="300"> 
Post trimming | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_post_trimming/quality_across_bases_1.png" width="350" height="300">   |  <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_post_trimming/quality_across_bases_2.png" width="350" height="300"> 

## Evaluation of the assemblies

### Evaluation using QUAST

|      **Genome statistics**     | **Canu** | **Spades** |
|:------------------------------:|:--------:|:----------:|
|     **Genome fraction (%)**    |  99.987  |   98.604   |
|      **Duplication ratio**     |   1.015  |    1.017   |
|    **Total aligned length**    |  2807278 |   2773928  |
|            **NGA50**           |  2763567 |   355919   |
|            **LGA50**           |     1    |      3     |
|       **# misassemblies**      |     0    |      0     |
|  **# mismatches per 100 kbp**  |   4.01   |    13.24   |
|    **# indels per 100 kbp**    |   4.52   |    0.73    |
|      **# N's per 100 kbp**     |     0    |      0     |
|          **# contigs**         |     9    |     27     |
|       **Largest contig**       |  2763567 |   550349   |
|        **Total length**        |  3135573 |   3110784  |
| **Total length (>= 50000 bp)** |  2979568 |   2874787  |

| GC content plot   |  Cumulative length plot
|:-------------------------:|:-------------------------:|
<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/quast_both_assemblies/GC_content_plot.png" width="350" height="300">| <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/quast_both_assemblies/cumulative_plot.png" width="350" height="300">

### Evaluation using Mummerplot

| Mummerplot for Canu assembly   |  Mummerplot for Spades assembly
|:-------------------------:|:-------------------------:|
<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/canu_assembly/mummerplot_evaluation/canu_assembly_mummerplot.png" width="300" height="300"> |  <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/spades_assembly/mummerplot_evaluation/spades_assembly_mummerplot.png" width="300" height="300">

## Synteny comparison

### BLAST result

<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/whole_assembly_blast/act_plot.png" width="450" height="350">

## Plasmid identification

# Transcriptomic Data

## Differential expression analysis