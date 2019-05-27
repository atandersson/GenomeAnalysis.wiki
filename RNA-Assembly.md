Transcriptomic data is hard to work with, especially for short reads. To get a better picture of what is actually being expressed in our species we need to do an RNA Assembly. As RNA-seq data has a different biological function than DNA we will need a different assembler than the ones we used for DNA Assembly.

---

[Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Running-Trinity) is a software that assembles the RNA-seq read data into longer sequences of RNA. Since it was not possible to run the paired and unpaired read together, they were ran seperately.

Code for assembling paired reads can be found [here](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_4_trinity_rna_seq_paired.sh) and code for assembling unpaired reads can be found [here](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_4_trinity_rna_seq_unpaired.sh).