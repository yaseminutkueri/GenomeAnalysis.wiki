### Reads quality control

- What is the structure of a FASTQ file?

FASTQ files are made up of blocks of 4 lines. The first line starts with an @ symbol and is the identifier. It contains information about the sequence like the run, lane, etc. The second line has the sequence. The third line is a + sign that functions as a separator. The fourth line has the Phred quality score for each base represented with ASCII characters.

<img src="https://compgenomr.github.io/book/images/fastqPic.png" width="400" >

- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?

The quality for each base is found in the fourth line in each block. The Phred quality scores are encoded as ASCII characters.

<img src="https://www.drive5.com/usearch/manual/qscores.gif" width="400">

- How is the quality of your data?

As can be seen in the results page, the quality of my reads was high. There were no problems about low quality.

- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

I do not observe issues in my data but some possible reasons for issues could be errors caused by the sequencing method used and low quality of the samples being sequenced. For example, Illumina sequencing can have GC bias if the GC content varies and might call the wrong base due to the fluorescent lights not being read properly. PacBio sequencing has problems with indels and Nanopore sequencing can't read repeat regions accurately. 

### Reads preprocessing

- How many reads have been discarded after trimming?

No reads have been discarded.

- How is the quality of your data after trimming?

The overall quality has not been changed as the data was already high quality pre-trimming and did not have any adapters. The lengths of some reads decreased due to the trimming of low quality bases but overall, the read quality is still high.

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

<pre>

LEADING: The number of bases that will be trimmed from the beginning of the read if they are low quality 
based on a specified threshold.
TRAILING: The number of bases that will be trimmed from the end of the read if they are low quality 
based on a specified threshold.
SLIDINGWINDOW: The window size that will be used to interate over the reads and remove the bases 
that are low quality. It calculates the average quality score of the window and trims the bases 
if the average is below the threshold.
</pre>

### Genome and Metagenome Assembly

- What information can you get from the plots and reports given by the assembler (if you get any)?

Canu provides a report with the length distribution of the reads, the length of each contig and statistics about each one of the three steps. 
Spades provides the assembly graph. This can be used to visualise the assembly using a graph and be used to fix problems with the assembly using other methods. 


- What intermediate steps generate informative output about the assembly?

During the Canu run, the preprocessing gives a report of the reads like the distribution of their length and quality. With each further step, the number of reads and read length distributions are given again if they have changed.

- How many contigs do you expect? How many do you obtain?

I expected one contig for the main chromosome and 1 for each of the 6 plasmids, so 7 in total. The Canu assembly resulted in 9 contigs while the Spades assembly resulted in 27 contigs.

- What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a sequence of DNA that is assembled from reads coming from the same DNA molecule does not contain any gaps.

A unitig can contain gaps. It is obtained by the assembly of reads from the same DNA molecule as well but there might be gaps if the coverage is not sufficient.

So, the main difference is the fact that a contig is contiguous while a unitig can have gaps.

- What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a group of contigs that are joined together to assemble a section of a genome. It might contain gaps between the contigs. 

<img src="https://mycocosm.jgi.doe.gov/help/screenshots/contigscaff2.gif" width="400">

- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

A k-mer is a sequence of DNA that is of length k that is obtained from a longer DNA sequence using a sliding window. A big k-mer size allows more specific matches to be found and can relieve problems with repeat regions but it also increases computational complexity. Small k-mer sizes make it easier to compute the assembly but smaller sections are more like to be misassembled especially due to repeats. Since bacterial genomes do not have many repeats, a smaller kmer size is not a big problem for my assembly. However for eukaryotic genomes, a larger kmer size could be required.

- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Read correction is the step where the assembler corrects errors in the reads before the assembly starts. It can fix base calling errors and other errors caused by the sequencing method used. It is especially important when using reads from PacBio or Nanopore which are methods with intrinsic errors.

- How different do different assemblers perform for the same data?

Only one assembler has been used for each read file so our results are not directly comparable. However, it can be said that Canu performs better with long reads while Spades is a better choice for hybrid assemblies and short reads. If the same reads were used in both assemblers, one of them would perform less due to the algorithms they use and the assumptions they make.

- Can you see any other letter apart from AGTC in your assembly? If so, what are
those?

No, there are no other letters in my assemblies.

### Assembly evaluation

- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

N50 is the length of the shortest contig in the group of contigs that make up 50% of the assembly using the lowest number of contigs. Similarly, N90 is the length of the shortest contig for the group that makes up 90% of the assembly. L50 is the lowest number of contigs that make up 50% of the assembly. Which measure is the best depends on the goal of the assembly. If we want to compare multiple assemblies and determine which one makes up a more complete assembly, we can use N50 values. If we want to look at the genes and are not interested in the whole assembly, the number of ORFs and the completeness can be more important.

- How does your assembly compare with the reference assembly? What can have caused the differences?

When compared to the reference genome, my assembly includes more contigs that correspond to the plasmids. The reference only includes the chromosome sequence. If we only take into account the chromosome sequence, my assembly does not map fully. The reason for the difference could be due to errors made by the assembler or because the reads originate from different strains. There could be differences in the genomes of two different strains even if they are the same species.

- Why do you think your assembly is better/worse than the public one?

My assembly most likely represents this strain better than the reference genome. Since this strain survives well in human serum, its genome should have differences from the other strains. So, it can't be expected for my assembly to match the reference genome completely. While some differences can be errors, some of them would be the reason why this strain has higher survival.


### Annotation

- What types of features are detected by the software? Which ones are more reliable a priori?

CDS, tmRNA, tRNA and rRNA have been detected.

- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

Feature type | Count
-- | --
CDS | 3118
tmRNA | 1
tRNA | 70
rRNA | 18

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

Eukaryotic genomes are more complex than prokaryotic genomes. They have more repeats, noncoding regions, transposons, etc. This means that there are more elements that need to be identified and annotated. Alternative splicing also means that one gene sequence can lead to multiple proteins, which makes it much harder to annotate all possible protein products. Eukaryotic genomes are also have higher variance so it is harder to annotate an unknown genome using the references we have at hand.

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

1372 genes are annotated as hypothetical protein. This means that there is a sequence that should be a protein but there is no known annotation in the database in order to determine its function. In order to find the function of these genes, we can use BLAST to find similar sequences from other organisms or use experimental testing. 

- How can you evaluate the quality of the obtained functional annotation?

We can compare out annotations to literature, if it exists. We can check for universally conserved genes and sequences as we would expect to find those in our assembly as well. 

- How comparable are the results obtained from two different structural annotation
softwares?

The results of the annotation depend on the databases used by the softwares and the algorithms they use. So, they would not give exactly the same output. However, if we use the same assembly in two different softwares, we would expect some annotations to be identical as there would be genes that are conserved and easier to annotate than others.

### Homology search

- How relevant is the output format that you choose?

The output format determines if the output is human readable or if it can be used as an input for programs like Artemis ACT. The results are not affected.

- How do the resulting hits vary when you change the minimum e-value?

The minimum e-value is used to filter results based on their statistical significance. It is similar to a p value but it is specific to BLAST. The e-value is the number of hits that are expected to be seen with the given score or better by chance. A lower e value means a more significant match. So, a lower threshold will lead to less results being shown but their statistical significance will be high. A higher threshold will show more results that are not as significant.

- How is the alignment score calculated?

The BLAST alignment score is calculated by assigning a score to each pair and adding those scores up. The score values are determined by commonly used matrices like BLOSUM and PAM. Gaps have specific penalties that can be determined by the user.  

- How important is the number of threads when you blast against a database, or
against a particular sequence?

A higher number of threads means that our analysis will go faster but it will require more memory. For BLASTing against a database, it is very helpful to use multiple threads as there are more sequences to be scanned. When BLASTing against a single sequence, there is no need for multiple threads as the process will be fast with just one thread anyways.

### Mapping

- What percentage of your reads map back to your contigs? Why do you think that is?

The percentage of RNASeq reads that map to my assembly for each sample are given in the table. The unmapped regions could be due to errors in my assembly or repeat regions, even though the bacterial genome does not have many of those.

|   **Sample**   | **Mapped %** |
|:--------------:|:------------:|
| **ERR1797969** |     98.25    |
| **ERR1797970** |     98.35    |
| **ERR1797971** |     98.30    |
| **ERR1797972** |     98.59    |
| **ERR1797973** |     98.65    |
| **ERR1797974** |     98.64    |

- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

Eukaryotic mapping would have more problems since eukaryotic genomes have a lot of repeat regions. This makes it harder to map the mRNA reads correctly because it is not possible to understand which section the reads should be mapped to. With prokaryotic genomes, it is easier but still not perfect. There are some repeat regions, though not as common as the eukaryotic genomes. 

- What percentage of reads map to genes?

| Sample           | Total Number of Reads | # Not Mapped to Any Features | # Mapped to Genes | % Mapped to Genes |
|------------------|-----------------------|------------------------------|-------------------|-------------------|
| ERR1797969_Serum | 26,172,315            | 8,585,451                    | 17,586,864        | 67.20       |
| ERR1797970_Serum | 29,422,980            | 9,274,239                    | 20,148,741        | 68.48       |
| ERR1797971_Serum | 28,111,999            | 9,321,737                    | 18,790,262        | 66.84       |
| ERR1797972_BH    | 27,538,352            | 2,149,632                    | 25,388,720        | 92.19       |
| ERR1797973_BH    | 27,418,670            | 2,143,612                    | 25,275,058        | 92.18       |
| ERR1797974_BH    | 24,849,674            | 2,040,556                    | 22,809,118        | 91.79       |

- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?

The data we have mapped is RNA-Seq reads from Illumina sequencing. It is possible that these reads were not mapped because of an error in the assembly. Since they are RNA reads, we would expect them to map to genes that are being expressed. So, the unmapped reads are due to errors with the sequencing, assembly or mapping processes.  

| Sample           | Number of reads not mapped to any features |
|------------------|--------------------------------------------|
| ERR1797969_Serum | 8,585,451                                  |
| ERR1797970_Serum | 9,274,239                                  |
| ERR1797971_Serum | 9,321,737                                  |
| ERR1797972_BH    | 2,149,632                                  |
| ERR1797973_BH    | 2,143,612                                  |
| ERR1797974_BH    | 2,040,556                                  |


- What do you interpret from your read coverage differences across the genome?

The coverage plots of the BAM files visualised by Artemis show that the Serum and BH samples show differences in coverage in some genes. There is very little variation between samples from the same condition. The fact that the two conditions have different coverages in different genes means that their expression levels differ. When we look at the differentially expressed genes, we see a big difference in the coverage plots. Which supports our findings.


- Do you see big differences between replicates?

No, the statistics for the samples from the same condition are very similar.

### Post-mapping analyses

- What is the structure of a SAM file, and how does it relate to a BAM file?

A SAM file stores a sequence alignment. The header section that is at the top of file holds information about the reference that the reads were mapped to and other necessary information. It is followed by the alignment. Each line has 11 mandatory fields shown below. A BAM file is a compressed SAM file.

<img src="https://www.samformat.info/images/sam_format_annotated_example.5108a0cd.jpg" width="500">

- What is the structure of vcf and bcf files?

VCF and BCF files store variant information. The VCF file has a header that gives information about the samples the variants was called from and each of the fields in the file. The BCF file is a more compact representation of the VCF file. 

<img src="https://davetang.github.io/learning_vcf_file/img/vcf_format.png" width="500">
<img src="https://upload.wikimedia.org/wikipedia/commons/3/39/Binary_BCF_versus_VCF_format.png" width="500">

- What is the difference between the variant quality, the mapping quality and the fastq quality?

Variant quality is a measure of confidence of a variant call. It is calculated based on the likelihood of the variant call being true or false.

Mapping quality is a measure of the confidence in the alignment of a read to a reference genome. It is calculated based on the number of possible mapping positions for the read and the quality of the best mapping position. 

FASTQ quality is a measure of the confidence in the base call accuracy of the sequencing data. It is calculated based on the probability of the base call being incorrect.

### Read counting

- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

Most of the genes are expressed. Out of 3118 genes, on average 150 of them have a count of 0 for the six samples. If we increase the threshold to 10, the number increases to 300 which still means that the majority of the genes are expressed. There is no universal threshold for gene expression cutoff. However, looking at the histogram in more detail shows that there is a drop at number of genes that have 8 reads. So, we could use 8 as the threshold for this analysis.

<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/differential_expression_analysis/gene_expression_counts.png" width="500">

### Expression analyses

- If your expression results differ from those in the published article, why could it be?

The expression results are different between my results and the published article. The difference could be caused by the number of samples included in the analysis, the method used to count the reads or the mapping of the reads. My assembly is also different from theirs, which leads to reads being mapped to different sections of the assembly and resulting in different expression counts.

- How do the different samples and replicates cluster together?

The samples that were grown in serum and BH cluster together. Their expression levels are similar within each group, which is an expected and positive result.

- What effect and implications has the p-value selection in the expression results?

The p value helps us evaluate if the difference between the expression levels are statistically significant or not. A p value < 0.05 means that the difference in the expression levels is significant, it is not likely to have happened by chance. So, those results are the ones we should accept at showing real difference between the two conditions.

- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?

The q value is the multiple testing corrected p value. We should use the q value for our results since we have multiple null hypotheses that we are testing for simultaneously.

- Do you need a normalization step? What would you normalize against? Does
DESeq do it?

Normalization is required to account for differences like library sizes and gene length. The goal is to remove artificial differences and only compare the biological differences when we check for differential expression. DESeq internally normalizes the reads based on the geometric mean for each gene across all samples.

- What would you do to increase the statistical power of your expression analysis?

We could include more samples from each condition in order to be more confident about our expression levels. More replicates lead to higher confidence.
