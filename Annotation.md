After we have an assembled genome, the next step is to predict what genetic elements we can find in our assembly. We need to do an Annotation. There are some softwares used for Annotation, both automated and manual pipelines. Automated pipelines may sound like an easier solution, but this results in a higher risk of errors. Because of this, I decided to go with a manual approach.

---

[Maker2](https://reslp.github.io/blog/My-MAKER-Pipeline/) is a good way to manually annotate the genome. As the number of scaffolds was high, both for SOAPdenovo and SPAdes, I went with the reference genome for annotation and the other analyses following it.

## Step 1

First of all, I made the control files for Maker:

```sh
$ maker -CTL
```

I then edited the *maker_opts.ctl* file that was created, by adding the reference genome:

```ctl
genome=/home/nordman/private/genome_analysis/GenomeAnalysis/data/reference_genome_unzipped.fasta #genome sequence (fasta file or fasta embeded in GFF3 file)
```
Adding the results from the RNA Assembly:

```ctl
est=/home/nordman/private/genome_analysis/GenomeAnalysis/results/4_transcriptome_assembly/trinity-combined/combined_scripts.fasta #set of ESTs or assembled mRNA-seq in fasta format and protein= #protein sequence file in fasta format (i.e. from mutiple oransisms)
```
and telling Maker to predict genes based on RNA evidence:

```ctl
est2genome=1 #infer gene predictions directly from ESTs, 1 = yes, 0 = no
```

I saved the changes in the control file and ran Maker for the first time:

```sh
$ maker
```

## Step 2
Once the first step was done, the results from the first maker run was extracted:

```sh
$ gff3_merge -d reference_genome_unzipped_master_datastore_index.log
```
And the files necessary for SNAP was generated:

```sh
$ maker2zff reference_genome_unzipped.all.gff
```
And the created files were validated with fathom to detect erroneous predictions:

```sh
$ fathom genome.ann genome.dna -validate > snap_validate_output.txt
```
And the erroneous lines were printed:

```sh
$ cat snap_validate_output.txt | grep "error"
```
And there were no errors in the file so there was nothing to remove. Then the remaining files required for training SNAP were created:

```sh
$ fathom genome.ann genome.dna -categorize 1000
$ fathom uni.ann uni.dna -export 1000 -plus 
$ forge export.ann export.dna
```
And lastly, hmm-assembler was used:

```sh
$ hmm-assembler.pl my_genome . > my_genome.hmm
```

## Step 3

The *maker_opts.ctl* file was changed to predict based on results from SNAP and not from genomic with transcriptomic data:

```ctl
snaphmm=/home/nordman/private/genome_analysis/GenomeAnalysis/results/6_maker_annotation/reference_snap/reference_genome_unzipped.maker.output/reference_genome.hmm #SNAP HMM file
```
And:

```ctl
est2genome=1 #infer gene predictions directly from ESTs, 1 = yes, 0 = no
```
Maker was run again:
```sh
$ maker
```

## Step 4

SNAP training, as described in step 2 and 3, was repeated one more time. I only had 25 genes and I did not want to lose more genes by overtraining my model. This is why I stopped after the second run of SNAP.

## Step 5

Now it was time for AUGUSTUS. The relevant scripts (not included in Maker and used down below) were found on GitHub using Google and downloaded to my UPPMAX folder. The first script was run:

```sh
$ zff2augustus_gbk.pl > augustus.gb
```

As there were 25 genes, 13 was used for training and 12 for testing:

```sh
$ perl randomSplit.pl augustus.gbk 100
```
As a student, I did not have write access to the config folder in UPPMAX that is used for AUGUSTUS. Instead, I copied the entire config folder and enabled read and write access to that folder. Then I changed the AUGUSTUS config path:

```sh
$ export AUGUSTUS_CONFIG_PATH="/home/nordman/private/genome_analysis/GenomeAnalysis/results/6_maker_annotation/reference_augustus/reference_genome_unzipped.maker.output/config"
```
I then added *M. Natalensis* as a species:

```sh
$ new_species.pl --species=Mnatalensis
```

And then training and testing begun:

```sh
$ etraining --species=Mnatalensis augustus.gbk.train
$ augustus --species=Mnatalensis augustus.gbk.test | tee first_training.out
```

The prediction parameters were then optimized in AUGUSTUS:

```sh
$ optimize_augustus.pl --species=Mnatalensis augustus.gbk.train
```

Lastly, AUGUSTUS was retrained and tested:

```sh
$ etraining --species=Mnatalensis augustus.gbk.train
$ augustus --species=Mnatalensis augustus.gbk.test | tee second_training.out
```

## Step 6

The *maker_opts.ctl* file was modified one last time by adding:

```ctl
augustus_species=Mnatalensis #Augustus gene prediction species model
```

And:

```ctl
keep_preds=1 #Concordance threshold to add unsupported gene prediction (bound by 0 and 1)
```

Now, Maker was run one last time:
```sh
$ maker
```