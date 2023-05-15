# Genomic Data

## FastQC results for Illumina reads before and after trimming

The Illumina reads were trimmed. So, the initial quality check results showed no adapters in the sequences and high quality reads. After running the Trimmomatic command, the quality of the reads were maintained. However, while the initial reads were all 90 bp long, the lengths ranged between 76-90 bp after the trimming process. This is because of the SLIDINGWINDOW, LEADING and TRAILING parameters given to the command. The program clips the reads on each end based on the number of bases given for these parameters if the quality is below a threshold. Thus, some reads become shorter even though no adapters have been trimmed. The decline of quality towards the end of the read is expected and even the decreased quality values are in the high range. Overall, the quality of the reads are high and they can be used for future analyses.

| | Per base sequence quality for read file 1   |  Per base sequence quality for read file 2
|:-------------------------:|:-------------------------:|:-------------------------:|
Pre trimming | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_pre_trimming/quality_across_bases_1.png" width="350" height="300">  | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_pre_trimming/quality_across_bases_2.png" width="350" height="300"> 
Post trimming | <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_post_trimming/quality_across_bases_1.png" width="350" height="300">   |  <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/illumina_post_trimming/quality_across_bases_2.png" width="350" height="300"> 

## Evaluation of the assemblies

### Evaluation using QUAST

The Canu assembly covered 85.21% of the genome while the Spades assembly covered 84.269%, which is slightly less. The duplication ratios and total aligned lengtHs are very similar to each other. The main difference between the assemblies comes from the number of contigs. The Canu assembly has 9 contigs while the Spades assembly has 27 contigs. The Canu contigs are longer. 

The LGA50 value shows the minimum number of aligned blocks that cover 50% of the genome. NGA50 shows the shortest aligned block length in the blocks included in the LGA50 count. The blocks are portions of the contigs that have been separated due to misassemblies. For the two assemblies, the LGA50 values are very similar but the NGA50 value of the Canu assembly is higher, which means that the contigs are separated into larger blocks. The Spades assembly has less misassemblies, but it also covers less of the reference genome. The two assemblies show almost identical GC content graphs. 

If we compare the QUAST quality reports, the Canu assembly has performed better as it has larger contigs, covers more of the genome and the number of misassemblies is not much higher than the Spades assembly.

|      **Genome statistics**      | **Canu** | **Spades** |
|:-------------------------------:|:--------:|:----------:|
|     **Genome fraction (%)**     |   85.21  |   84.269   |
|      **Duplication ratio**      |   1.039  |    1.037   |
|     **Total aligned length**    |  2582278 |   2550646  |
|            **NGA50**            |   29113  |    25233   |
|            **LGA50**            |    27    |     28     |
|       **# misassemblies**       |    188   |     177    |
| **Misassembled contigs length** |  2763567 |   2716690  |
|   **# mismatches per 100 kbp**  |  391.89  |   389.15   |
|     **# indels per 100 kbp**    |   18.77  |    14.63   |
|          **# contigs**          |     9    |     27     |
|        **Largest contig**       |  2763567 |   550349   |
|         **Total length**        |  3135573 |   3110784  |
|  **Total length (>= 50000 bp)** |  2979568 |   2874787  |

| GC content plot   |  Cumulative length plot
|:-------------------------:|:-------------------------:|
<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/quast_both_assemblies/GC_content_plot.png" width="350" height="300">| <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/quast_both_assemblies/cumulative_plot.png" width="350" height="300">

### Evaluation using Mummerplot

The Mummerplot graphs visualise the comparison between the assembly (y axis) and the reference genome (x axis). The red dots show the forward aligned regions and the blue shows inversions. For the Canu assembly, there are 4 clear diagonal lines, two of them inversions, that show longer sections that were aligned to the reference genome. The Spades assembly has multiple shorter aligned segments that are spread throughout a higher number of contigs. These graphs show that the Canu assembly has larger sections that are aligned to the reference genome while the Spades assembly does not contain the same regions.

| Mummerplot for Canu assembly   |  Mummerplot for Spades assembly
|:-------------------------:|:-------------------------:|
<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/canu_assembly/mummerplot_evaluation/canu_assembly_mummerplot.png" width="300" height="300"> |  <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/quality_checks/spades_assembly/mummerplot_evaluation/spades_assembly_mummerplot.png" width="300" height="300">

## Functional and Structural Annotation

### Annotation of the Canu assembly

CDS, tmRNA, tRNA and rRNA have been detected. The counts per contig and per feature type can be found in the tables below.

|    **Contig**   | **Number of Annotations** |
|:---------------:|:-------------------------:|
| **tig00000001** |            2775           |
| **tig00000002** |            216            |
| **tig00000003** |             43            |
| **tig00000004** |             29            |
| **tig00000005** |             51            |
| **tig00000006** |             23            |
| **tig00000007** |             30            |
| **tig00000008** |             35            |
| **tig00000009** |             23            |

Feature type | Count
-- | --
CDS | 3118
tmRNA | 1
tRNA | 70
rRNA | 18

### Antibiotic Resistance Genes

Out of all the annotations, 8 are related to drug resistance. 6 are found in the chromosome (contig 1) and 2 are found in contig 5, which has been mapped to plasmid 2. The annotations for the 8 genes are as follows.

The two genes in contig 5 are annotated to be vancomycin resistance genes. The strain we are working on is called vancomycin-resistant Enterococcus faecium. So, we can attribute the resistance to these two annotations found in the plasmid.

<pre>
tig00000001	Prodigal:002006	CDS	463480	464664	.	+	0	ID=EFEADKAH_00475;Name=tetA;gene=tetA;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P02981;locus_tag=EFEADKAH_00475;product=Tetracycline resistance protein%2C class C
tig00000001	Prodigal:002006	CDS	614833	615075	.	+	0	ID=EFEADKAH_00624;Name=fosX;db_xref=COG:COG0346;gene=fosX;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:Q8Y6I2;locus_tag=EFEADKAH_00624;product=Fosfomycin resistance protein FosX
tig00000001	Prodigal:002006	CDS	995004	995936	.	-	0	ID=EFEADKAH_01039;eC_number=3.6.3.-;Name=lnrL;db_xref=COG:COG1131;gene=lnrL;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P94440;locus_tag=EFEADKAH_01039;product=Linearmycin resistance ATP-binding protein LnrL
tig00000001	Prodigal:002006	CDS	1156345	1157817	.	-	0	ID=EFEADKAH_01171;Name=bmr3;gene=bmr3;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P96712;locus_tag=EFEADKAH_01171;product=Multidrug resistance protein 3
tig00000001	Prodigal:002006	CDS	2560737	2562488	.	+	0	ID=EFEADKAH_02578;eC_number=3.6.3.-;Name=yheI;db_xref=COG:COG1132;gene=yheI;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:O07550;locus_tag=EFEADKAH_02578;product=putative multidrug resistance ABC transporter ATP-binding/permease protein YheI
tig00000001	Prodigal:002006	CDS	2562488	2564272	.	+	0	ID=EFEADKAH_02579;eC_number=3.6.3.-;Name=yheH;db_xref=COG:COG1132;gene=yheH;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:O07549;locus_tag=EFEADKAH_02579;product=putative multidrug resistance ABC transporter ATP-binding/permease protein YheH
tig00000005	Prodigal:002006	CDS	5935	6966	.	+	0	ID=EFEADKAH_03064;eC_number=6.1.2.1;Name=vanA_1;gene=vanA_1;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P25051;locus_tag=EFEADKAH_03064;product=Vancomycin/teicoplanin A-type resistance protein VanA
tig00000005	Prodigal:002006	CDS	38357	39388	.	+	0	ID=EFEADKAH_03104;eC_number=6.1.2.1;Name=vanA_2;gene=vanA_2;inference=ab initio prediction:Prodigal:002006,similar to AA sequence:UniProtKB:P25051;locus_tag=EFEADKAH_03104;product=Vancomycin/teicoplanin A-type resistance protein VanA
</pre>

## Synteny comparison

### BLAST result

The Artemis ACT plots of the results of a BLAST query between the Canu assembly and the reference genome shows that contig 1 of the assembly is mapped to the reference. There are two large inversions and two sections that are mapped in the forward direction to the reference genome. However, since this genome is circular, the inversions are actually not two separate regions but one larger region, the same goes for the forward mapped regions. So, our assembly contains one inverse region and the rest is mapped in the forward direction to the reference genome. As shown by the QUAST report, not all of the reference genome is found in our assembly but around 85% can be aligned to the reference. So, we can say with confidence that contig 1 is the genomic DNA of the bacteria 

<img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/whole_assembly_blast/act_plot.png" width="450" height="350">

## Plasmid identification

In order to identify what the other contigs are, they were BLASTed against the nt database. The following table shows the plasmid of Enterococcus faecium strain E745 that had the top hits for each contig. For the plots, the top axis shows the contigs and the bottom axis shows the plasmid. Every hit between the two sequences is plotted on the graph.

Contigs 2, 5, 7 and 9 are mapped almost fully to the plasmids. So, we can say that those contigs correspond to plasmids 1, 2, 4 and 3 respectively. For the other contigs, the hits do not cover the whole plasmid. However, contigs 3 and 6 each cover one half of plasmid 5. This tells us that the sequence that should fully map to plasmid 5 has been split into two contigs, perhaps because the middle sequence is missing or was misassembled. Contig 4 maps to a small part of plasmid 1. Contig 2 has been fully mapped to plasmid 1 so it is possible that contig 4 has been wrongly assembled as a separate contig while the reads are supposed to belong to contig 2. Contig 8 is the only one that maps to a unique plasmid and does not cover the whole sequence. So, we can't confidently say that contig 8 corresponds to plasmid 6.

| Contig # |                  Enterococcus faecium strain E745 plasmid with the top BLAST hits                  |                                                                        BLAST hit graph                                                                        |
|:--------:|:--------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|     2    | Enterococcus faecium strain E745 plasmid pl1, complete sequence (gi\|1072836619\|gb\|CP014530.1\|) |  <img src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig2.png" width="300" height="300"> |
|     3    | Enterococcus faecium strain E745 plasmid pl5, complete sequence (gi\|1072836925\|gb\|CP014534.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig3.png" width="300" height="300"> |
|     4    | Enterococcus faecium strain E745 plasmid pl1, complete sequence (gi\|1072836619\|gb\|CP014530.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig4.png" width="300" height="300"> |
|     5    |  Enterococcus faecium strain E745 plasmid pl2, complete sequence (gi\|1072836838\|gb\|CP014531.1\| | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig5.png" width="300" height="300"> |
|     6    | Enterococcus faecium strain E745 plasmid pl5, complete sequence (gi\|1072836925\|gb\|CP014534.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig6.png" width="300" height="300"> |
|     7    | Enterococcus faecium strain E745 plasmid pl4, complete sequence (gi\|1072836895\|gb\|CP014533.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig7.png" width="300" height="300"> |
|     8    | Enterococcus faecium strain E745 plasmid pl6, complete sequence (gi\|1072836994\|gb\|CP014535.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig8.png" width="300" height="300"> |
|     9    | Enterococcus faecium strain E745 plasmid pl3, complete sequence (gi\|1072836880\|gb\|CP014532.1\|) | <img src=" https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/synteny_analysis/per_contig_blast/kablammo_plots/contig9.png" width="300" height="300"> |

# Transcriptomic Data

## Differential expression analysis

HTSeq-count was used to count the reads for each gene in each sample and then Deseq2 was used for the differential expression analysis. Following the method used by the paper, the genes with an adjusted p value < 0.05 and a log2FoldChange value < 0.5 or > 2 were kept for future analysis. 1726 genes passed these threshold. 

The top 40 genes with the most significant adjusted p values and highest Log2FoldChange values were used for the heatmap. 12 out of these 40 genes were annotated as hypothetical proteins. The others are given in the table below the heatmap with the gene names and their products. All 40 of the genes are found in contig 1, which has been previously proven to be the chromosome.

As can be seen from the heatmap, all but 2 of the top 40 genes are upregulated in the bacteria that grow in the serum. Most noteably, the purX genes that are involved in the purine metabolism are all upregulated in the bacteria that grow in the serum. Aside from the purine metabolism, there are three genes involved in petrobactin binding that were also all upregulated and some genes involved in oligopeptide transport. The two genes that are lower expressed in the serum are lacC1 and lacS. lacS is responsible for the transport of beta galactosides into the cell and lacC1 is involved in the carbohydrate mechanism.

The paper has found 37 significantly differentially expressed genes, 29 located on the chromosome and eight on plasmids. The results presented in the paper also show that the genes involved in the purine pathway are expressed higher in human serum and are involved in the survival of the bacteria. They have also shown that genes in the pyrimidine pathway and carbohydrate uptake are higher expressed in the serum. My results do not include those genes. This might be because they have less significance than the 40 genes listed below or due to differences in our assemblies.

<img align="left" src="https://github.com/yaseminutkueri/GenomeAnalysis/blob/main/differential_expression_analysis/heatmap_filtered.png" width="500">

|  **Annotation ID** |     **Gene name**    |                     **Gene product**                     | **log2FoldChange** |  **pAdj** |
|:------------------:|:--------------------:|:--------------------------------------------------------:|:------------------:|:---------:|
| **EFEADKAH_00193** |        lacC_1        |                Tagatose-6-phosphate kinase               |      -6.070174     |  0.00E+00 |
| **EFEADKAH_00310** |        gspA_1        |                 General stress protein A                 |      7.549216      |  0.00E+00 |
| **EFEADKAH_00311** |        gspA_2        |                 General stress protein A                 |      7.422177      |  0.00E+00 |
| **EFEADKAH_00314** |         yghA         |               putative oxidoreductase YghA               |      7.332962      | 1.55E-276 |
| **EFEADKAH_00580** |         ydhF         |                    Oxidoreductase YdhF                   |      5.816687      |  0.00E+00 |
| **EFEADKAH_00581** |         purD         |            Phosphoribosylamine--glycine ligase           |      8.261611      | 5.51E-196 |
| **EFEADKAH_00582** |         purH         |       Bifunctional purine biosynthesis protein PurH      |      8.367902      | 3.51E-176 |
| **EFEADKAH_00583** |         purN         |        Phosphoribosylglycinamide formyltransferase       |      8.211937      | 2.03E-177 |
| **EFEADKAH_00584** |         purM         |      Phosphoribosylformylglycinamidine cyclo-ligase      |      8.439701      | 6.28E-240 |
| **EFEADKAH_00585** |         purF         |              Amidophosphoribosyltransferase              |      8.835577      | 5.57E-143 |
| **EFEADKAH_00586** |         purL         |  Phosphoribosylformylglycinamidine synthase subunit PurL |      8.951049      |  3.20E-89 |
| **EFEADKAH_00587** |         purQ         |  Phosphoribosylformylglycinamidine synthase subunit PurQ |      9.182182      |  3.80E-84 |
| **EFEADKAH_00588** |         purS         |  Phosphoribosylformylglycinamidine synthase subunit PurS |      9.543173      |  0.00E+00 |
| **EFEADKAH_00589** |         purC         | Phosphoribosylaminoimidazole-succinocarboxamide synthase |      9.021756      | 1.95E-116 |
| **EFEADKAH_00663** |        folT_1        |                  Folate transporter FolT                 |      6.999301      |  0.00E+00 |
| **EFEADKAH_01549** |         yclN         |      Petrobactin import system permease protein YclN     |      6.180805      |  0.00E+00 |
| **EFEADKAH_01550** |         yclO         |      Petrobactin import system permease protein YclO     |      6.007957      |  0.00E+00 |
| **EFEADKAH_01552** |         yclQ         |             Petrobactin-binding protein YclQ             |      6.050007      |  0.00E+00 |
| **EFEADKAH_01570** |         bioY2        |                 Biotin transporter BioY2                 |      5.946353      |  0.00E+00 |
| **EFEADKAH_01857** |         lacS         |                     Lactose permease                     |      -6.196008     |  0.00E+00 |
| **EFEADKAH_02156** |         celB         |       PTS system cellobiose-specific EIIC component      |      7.494181      | 7.32E-232 |
| **EFEADKAH_02199** |        clpP_1        |      ATP-dependent Clp protease proteolytic subunit      |      6.540121      |  6.48E-55 |
| **EFEADKAH_02307** |         dppE         |              Dipeptide-binding protein DppE              |      7.341831      |  0.00E+00 |
| **EFEADKAH_02309** |         oppB         |    Oligopeptide transport system permease protein OppB   |      7.192123      |  0.00E+00 |
| **EFEADKAH_02310** |         dppC         |     Dipeptide transport system permease protein DppC     |      6.666734      |  0.00E+00 |
| **EFEADKAH_02311** |        oppD_2        |      Oligopeptide transport ATP-binding protein OppD     |      6.444965      |  0.00E+00 |
| **EFEADKAH_02312** |        oppF_2        |      Oligopeptide transport ATP-binding protein OppF     |      6.438789      |  0.00E+00 |
| **EFEADKAH_02313** | ab initio prediction |           IS200/IS605 family transposase ISEfa4          |      6.461461      |  0.00E+00 |
