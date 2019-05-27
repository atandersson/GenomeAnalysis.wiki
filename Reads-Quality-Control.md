Before using the trimmed read data, it is always good to do Reads Quality Control (RQC). By checking the quality, we can find data that is of worse quality which can be removed early on in our project which will improve the overall quality of our project.

---

The software [FastQC](https://wiki.hpcc.msu.edu/display/Bioinfo/FastQC+Tutorial) was used for RQC as it is suitable for Illumina short reads. FASTQC was used on the following five datasets:
* WGS reads ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_1_rqc_wgs.sh))
* ChIP-seq reads ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_1_rqc_chip_seq.sh))
* RNA-seq pre-trimmed ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_1_rqc_rna_seq_trimmed.sh))
* RNA-seq raw reads ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_1_rqc_rna_seq_raw.sh))
* RNA-seq raw reads after trimming ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_1_rqc_rna_seq_raw_trimmed.sh))

All reads seemed to be of decent quality so I decided to move on with all the data (except for the raw data that was not trimmed).