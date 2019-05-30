In this section, the results from each part of the project are presented. As there was not always a way of visualizing the results between each step, some of the parts have more results to report than others.

## Reads Preprocessing

The Reads Preprocessing with Trimmomatic was successful. This was easy to validate as there was only one pair of files to preprocess and look at in the Reads Quality Control.

## Reads Quality Control

Multiple statistics were calculated by FastQC. In general, the quality of the Illumina short reads varied between good and decent. Figure 1-3 are examples of quality scores across all bases from FastQC for trimmed DNA, ChIP-seq and RNA-seq.

The quality of the raw RNA-seq reads increased after Reads Preprocessing. The quality scores across all bases before Trimmomatic can be seen in Figure 4 and after in Figure 5.

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_wgs.png)

<p align="center">Figure 1. Results from FastQC on the trimmed DNA reads.</p>

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_chip.png)

<p align="center">Figure 2. Results from FastQC on the trimmed ChIP-seq reads.</p>

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_trimmed.png)

<p align="center">Figure 3. Results from FastQC on the given trimmed RNA-seq reads.</p>

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_raw.png)

<p align="center">Figure 4. Results from FastQC on the raw RNA-seq reads before trimming with Trimmomatic.</p>

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/FastQC_rna_raw_trimmed.png)

<p align="center">Figure 5. Results from FastQC on the raw RNA-seq reads after trimming with Trimmomatic.</p>

## DNA Assembly

The SOAPdenovo assembly was successful without any major problems and the quality of the assembly got significantly better after GapCloser. SPAdes was more problematic as it kept running out of memory and more cores in UPPMAX were required. After running SPAdes and increasing the number of cores a few times, the assembly was successful.

## DNA Assembly Validation

The *de novo* assemblies done in SOAPdenovo with GapCloser and SPAdes were of different quality. For SOAPdenovo there were 261 294 scaffolds made up of 86 862 967 bases and for SPAdes there were 1 164 864 scaffolds made up of 114 900 536 bases. From these statistics it seems that the SOAPdenovo assembly was of better quality. However, the reference assembly was just one scaffold made up of 3 380 749 bases which showed that both assemblies were of low quality in need of further processing. Due to time limitations, it was not possible to proceed with the assembly as a full assembly would have taken days and I was already the student that has used up most UPPMAX resources in the course so far.

The results from MUMmer, shown in Figure 6 and Figure 7, revealed that the SPAdes assembly had more missalignments than the SOAPdenovo assembly. On the other hand, one could argue that the line in the SPAdes plot is straighter than the line in the SOAPdenovo plot and is an indication that the SPAdes assembly is of higher quality. My guess is that this is an artefact from the high number of SPAdes scaffolds and not higher quality. 

Unfortunately, I could not analyze the SPAdes assembly and compare it with other assemblies in QUAST [in browser](http://quast.bioinf.spbau.ru/) and calculate N50 for my SPAdes assembly. My scaffolds file was too large (~160 MB and QUAST accepted files up to 100 MB). I did not have time to run the QUAST software in UPPMAX as I was already [behind](https://github.com/atandersson/GenomeAnalysis/wiki/Daily-Work-Log) in my [time schedule](https://github.com/atandersson/GenomeAnalysis/wiki/Project-plan). The calculated N50 for SOAPdenovo was 32 522.

From all statistics I could produce I assumed that the SOAPdenovo assembly was of higher quality, even though SPAdes usually does better assemblies than SOAPdenovo.

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/soapdenovo.png)

<p align="center">Figure 6. MUMmerplot of SOAPdenovo assembly compared to the reference after running NUCmer. Please note that the "noise" next to the y-axis is the name of each indivudual scaffold.</p>

![](https://github.com/atandersson/GenomeAnalysis/blob/master/results/spades.png)

<p align="center">Figure 7. MUMmerplot of SPAdes assembly compared to the reference after running NUCmer. Please note that the "noise" next to the y-axis is the name of each indivudual scaffold.</p>

## RNA Assembly
## Annotation
## Aligner
## Differential Expression