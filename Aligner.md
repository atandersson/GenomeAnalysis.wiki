Aligning reads against a reference is useful when we want to account for differential expression of certain genes. It is important to keep in mind what type of organism we are working with when we are choosing our software. In our case, *M. natalensis* is an eukaryote and this means that our software also has to account for both exons and introns.

---

[Bowtie](http://bowtie-bio.sourceforge.net/tutorial.shtml) was used to create an index file using [this](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_7_bowtie_build.sh) code. [TopHat](https://ccb.jhu.edu/software/tophat/manual.shtml) was then used for aligning paired end reads in the three different development stages in the two different types of tissue:
* Stage: CS15, tissue: forelimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_forelimb_cs15.sh))
* Stage: CS15, tissue: hindlimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_hindlimb_cs15.sh))
* Stage: CS16, tissue: forelimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_forelimb_cs16.sh))
* Stage: CS16, tissue: hindlimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_hindlimb_cs16.sh))
* Stage: CS17, tissue: forelimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_forelimb_cs17.sh))
* Stage: CS17, tissue: hindlimb ([code](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_8_tophat_aligner_hindlimb_cs17.sh))