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

<p align="center">Figure 5. Result from FastQC on the raw RNA-seq reads after trimming with Trimmomatic.</p>

## DNA Assembly
## DNA Assembly Validation
## RNA Assembly
## Annotation
## Aligner
## Differential Expression