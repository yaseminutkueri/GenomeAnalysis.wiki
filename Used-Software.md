## Read trimming

Read trimming is a method used in next-generation sequencing data in order to remove low-quality bases or reads from the raw sequencing reads. This process helps to improve the accuracy and quality of further analyses such as genome assembly, read alignment, and variant calling.

### Trimmomatic

Trimmomatic is a commonly used tool for the trimming of Illumina reads. It uses a sliding window approach to remove low-quality bases or regions from both ends, based on thresholds specified by the user as well as removing adapters and scanning the whole read for low quality bases.

For paired end reads, the following syntax can be used:

```
trimmomatic PE -phred33 <read_directory> <paired output 1> <unpaired output 1> <paired output 2> <unpaired output 2> 
ILLUMINACLIP:<adapter FASTA>:2:30:10:2:True LEADING:<# of bases> TRAILING:<# of bases> MINLEN:<# of bases>
```


## Genome assembly

Genome assembly is the process of reconstructing the genome sequence from sequencing reads from different technologies like Illumina, PacBio and Nanopore. 

### Canu

Canu is a single-molecule sequence assembler that can generate high quality genome assemblies using long read sequencing technologies like Nanopore and PacBio. 

It has three steps
* Correction: improve the accuracy of bases in reads
* Trimming: trim reads to keep the section with the highest quality
* Assembly: order the reads into contigs, generate consensus sequences and create graphs of alternate paths

For PacBio reads, it can be used with the following syntax:

```
canu -p pacbio -d <output directory> genomeSize=<genome size> -pacbio-raw <PacBio read file>
```

### Spades

Spades is a hybrid assembler that can integrate both short and long read sequencing data to generate high quality genome assemblies. It works for Illumina reads and can additionally use PacBio or Nanopore reads for hybrid assemblies. It works the best for smaller genomes.

The assembly has four steps:
*  assembly graph construction: Spades creates a de Bruijn graph and detects and removes bubble and chimeric reads.
* pairs of k-mers adjustment: exact distances between k-mers in the genome are estimated.
* paired assembly graph construction
* contig construction: outputs contigs and allows to map reads back to their positions in the assembly graph after graph simplification

For a hybrid assembly using paired end Illumina reads and Nanopore reads, spades can be called with the following script:

```
spades.py --pe1-1 <illumina read file 1> --pe1-2 <illumina read file 2> --nanopore <nanopore read file> -k <k-mer size(s)> -o $<output directory>
```

## Read alignment

Read alignment is the process of mapping the sequencing reads to a reference genome or transcriptome.

### BWA

BWA is a package to map sequences against a reference. BWA-mem is most commonly used for Illumina reads up to 100bp.

All reference sequences first need to be indexed using the index command. This step ensures faster parsing of the reference during the mapping steps.

The output of BWA-mem is commonly piped to samtools commands. The output of the mapping process is a SAM file. However, SAM files are very large and can instead be stored and used as BAM files. The samtools commands allow us to only retain the BAM format file. Samtools is then used to create an index for the new BAM file. This index is required for steps like visualisation or some further analyses.

```
bwa index -p <prefix for index files> <reference fasta>

bwa mem <assembly_file> <paired end read file 1> <paired end read file 2> | samtools view -b | samtools sort -o <output BAM file>

samtools index <BAM file>
```


## Quality check

### Quast

Quast evaluates given assemblies using multiple metrics. It can take a reference to compare the assembly against and accepts multiple assemblies to output a single report for all of them. Some of the metrics it uses are Nx, GC content, number of contigs, coverage of reference. It outputs reports in TXT and PDF formats as well as HTML files with interactive graphs. 

```
quast.py <assembly file(s)> -l <labels for the assemblies> -r <reference file> -o <output directory> 
```

### Mummer

Mummer can be used to visualise similarities between an assembly file and a reference. It outputs a dotplot that shows exact matches between the two sequences. The mummer command outputs a file with the matches and the mummerplot command plots the graph that visualises this file. It plots the reference and the assembly on different axes and uses different colors to show reverse and forward matches.

```
mummer -mum -b <reference file> <assembly_file> > <output .mum filename>
mummerplot -Q <assembly_file> -t <output file format> -p <output prefix>  <.mum filename>
```

### FastQC

FastQC is used to evaluate the quality of raw sequence reads. It outputs metrics like number of reads, read length distribution, whether adapters are detected in the reads, the GC content distribution and per sequence quality scores. It is essential to make sure our reads are of high quality before proceeding with other analysis and checking if the trimming process succeeded in removing the adapters from our sequence.

```
fastqc <read files> -o <output directory>
```

## Functional and structural annotation

Functional and structural annotation is the process of assigning biological functions and structures to the genomic regions from an assembly file. 

### Prokka

Prokka is a popular tool used for functional and structural annotation of bacterial genomes. It can annotate CDS, rRNA, tRNA, and other non coding RNA regions as well as providing functional annotation by comparing the predicted proteins against difference databases.

```
prokka <assembly_file> --outdir <output directory> --prefix <output prefix>
```

## Differential analysis

Differential analysis is the process of identifying differentially expressed genes between multiple experimental conditions.

### HTSeq

HTSeq is a tool used for counting the number of reads that map to each gene or transcript. 

```
htseq-count -f <input format> -t <feature type count (CDS, exon, etc.) -i <gff file columns to be used as ID> <bam filename> <gff filename> > <output filename>
```

### Deseq2

Deseq2 is an R tool used for identifying differentially expressed genes between different experimental conditions using the counts from HTSeq.
