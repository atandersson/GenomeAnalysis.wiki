In this section, the results from each part of the project are presented. As there was not always a way of visualizing the results between each step, some of the parts have more results to report than others.

## Reads Preprocessing

The Reads Preprocessing with Trimmomatic was successful. This was easy to validate as there was only one pair of files to preprocess and look at in the Reads Quality Control.

## Reads Quality Control

Multiple statistics were calculated by FastQC. In general, the quality of the Illumina short reads varied between good and decent. Figure 1-3 are examples of quality scores across all bases from FastQC for trimmed DNA, ChIP-seq and RNA-seq.

The quality of the raw RNA-seq reads increased after Reads Preprocessing. The quality scores across all bases before Trimmomatic can be seen in Figure 4 and after in Figure 5.

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_wgs.png)<p align="center">Figure 1. Results from FastQC on the trimmed DNA reads.</p>

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_chip.png)<p align="center">Figure 2. Results from FastQC on the trimmed ChIP-seq reads.</p>

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_trimmed.png)<p align="center">Figure 3. Results from FastQC on the given trimmed RNA-seq reads.</p>

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_raw.png)<p align="center">Figure 4. Results from FastQC on the raw RNA-seq reads before trimming with Trimmomatic.</p>

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_raw_trimmed.png)<p align="center">Figure 5. Results from FastQC on the raw RNA-seq reads after trimming with Trimmomatic.</p>

## DNA Assembly

The SOAPdenovo assembly was successful without any major problems and the quality of the assembly got significantly better after GapCloser. SPAdes was more problematic as it kept running out of memory and more cores in UPPMAX were required. After running SPAdes and increasing the number of cores a few times, the assembly was successful.

## DNA Assembly Validation

The *de novo* assemblies done in SOAPdenovo with GapCloser and SPAdes were of different quality. For SOAPdenovo there were 261294 scaffolds made up of 86862967 bases and for SPAdes there were 1164864 scaffolds made up of 114900536 bases. From these statistics it seems that the SOAPdenovo assembly was of better quality. However, the reference assembly was just one scaffold made up of 3380749 bases which showed that both assemblies were of low quality in need of further processing. Due to time limitations, it was not possible to proceed with the assembly as a full assembly would have taken days and I was already the student that has used up most UPPMAX resources in the course so far.

The results from MUMmer, shown in Figure 6 and Figure 7, revealed that the SPAdes assembly had more missalignments than the SOAPdenovo assembly. On the other hand, one could argue that the line in the SPAdes plot is straighter than the line in the SOAPdenovo plot and is an indication that the SPAdes assembly is of higher quality. My guess is that this is an artefact from the high number of SPAdes scaffolds and not higher quality. 

Unfortunately, I could not analyze the SPAdes assembly and compare it with other assemblies in QUAST [in browser](http://quast.bioinf.spbau.ru/) and calculate N50 for my SPAdes assembly. My scaffolds file was too large (~160 MB and QUAST accepted files up to 100 MB). I did not have time to run the QUAST software in UPPMAX as I was already [behind](https://github.com/atandersson/GenomeAnalysis/wiki/Daily-Work-Log) in my [time schedule](https://github.com/atandersson/GenomeAnalysis/wiki/Project-plan). The calculated N50 for SOAPdenovo was 32522.

From all statistics I could produce I assumed that the SOAPdenovo assembly was of higher quality, even though SPAdes usually does better assemblies than SOAPdenovo.

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/soapdenovo.png)<p align="center">Figure 6. MUMmerplot of SOAPdenovo assembly compared to the reference after running NUCmer. Please note that the "noise" next to the y-axis is the name of each indivudual scaffold.</p>

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/spades.png)<p align="center">Figure 7. MUMmerplot of SPAdes assembly compared to the reference after running NUCmer. Please note that the "noise" next to the y-axis is the name of each indivudual scaffold.</p>

## RNA Assembly

RNA Assembly in Trinity ran successfully without any major problems, except for the paired and the unpaired reads which were unable to be ran simultaneously. The paired reads produced a total of 12149 transcripts and the unpaired reads produced a total of 957 transcripts, totaling 13106 transcripts in the combined results.

## Annotation

Annotation with Maker2 was easier than most other softwares used in this project. Practically, it was more time consuming as everything was done manually, but the upside was that it was easier to follow the workflow of the pipeline.

Two problems arose during Annotation. The first problem was students being unable to work in the config folder of AUGUSTUS. This was solved by creating a copy of the config folder and grant myself write permissions to the folder and changing the AUGUSTUS_CONFIG_PATH. The second problem was loading AUGUSTUS after loading Maker. As the two softwares used different versions of Perl, I was unable to run the AUGUSTUS step. This was solved by only loading Maker as Maker already includes AUGUSTUS.

After all steps of Maker2 were finished, a total of 35 candidate genes were found in the outfile.

## Aligner

TopHat was ran successfully for both fore- and hindlimb as well as the three different development stages, totaling a number of six seperate results, *accepted_hits.bam*. It was however hard to validate if everything was done correctly, as the outfiles consisted of thousands of lines of abbreviations.

## Differential Expression

After HTSeq was done with the counting for each tissue and development stage, it was time to visualize my results in R. Starting off, when I generated a shrunk log2 fold plot, I found three genes relevant in differentiating forelimb from hindlimb. These genes can be seen as red marks in Figure 8.

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/R_log_fold_plot.png)<p align="center">Figure 8. Shrunk log2 fold plot of the different genes expressed in the samples. Significant genes are marked with red and insignificant genes with grey.</p>

Looking att PITX1, the gene with the lowest p-value, we can see a clear seperation between fore- and hindlimb in Figure 9. Comparing between stages of development, there is no clear pattern in hindlimb (upper dots) but it seems that there is an increase over time in forelimb (lower dots).

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/R_lowest_pval_gene.png)<p align="center">Figure 9. The normalized counts in all samples for the gene with the lowest p-value, PITX1. Note that the upper dots are from hindlimb and the lower dots are from forelimb.</p>

A principal component analysis (PCA) was performed and the results can be seen in Figure 10. The first principal component covers 80% of the variance in the samples and the second component covers 17% of the variance. Also here, a clear difference between the different samples can be seen.

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/R_pca.png)<p align="center">Figure 10. The first (x-axis) and the second (y-axis) components from principal component analysis.</p>

As a last part of the visualization, the 35 genes from Maker2 and their expression levels were plotted as a heatmap which can be seen in Figure 11. There were a total of three genes with a p-value < 0.01, and these genes were PITX1 (p-value: 1.52e-95), UBE2B (p-value: 3.05e-03) and LOC107525399 (p-value: 5.80e-04). For biological interpretion of these genes, see the next section [Discussion](https://github.com/atandersson/GenomeAnalysis/wiki/Discussion).

>![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/R_heatmap.png)<p align="center">Figure 11. Heatmap of the 35 genes from Maker2 and their expression in the six different samples.</p>