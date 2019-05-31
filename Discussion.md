This section contains the biological interpretion of my results and a final discussion of the project.

## Interpretation of Results

As I mentioned under the [Results](https://github.com/atandersson/GenomeAnalysis/wiki/Results) section, there were three candidate genes that I found using Differential Expression:

* PITX1 - This gene had **really** high significance and is also the only gene that I found which is also mentioned in the paper. The gene provides instructions for making a protein that plays a critical role in development of the lower limbs. The PITX1 protein is found primarily in the developing legs and feet ([NIH](https://ghr.nlm.nih.gov/gene/PITX1)) so it definitely makes sense that it was overly expressed in the hindlimbs.
* UBE2B - This gene encodes a member of the E2 ubiquitin-conjugating enzyme family. This enzyme is required for post-replicative DNA damage repair ([NCBI](https://www.ncbi.nlm.nih.gov/kis/ortholog/7320/?scope=7776)). This gene is highly conserved in eukaryotic evolution so the gene most likely has the same function in *M. Natalensis*. My guess why the gene is overly expressed in the forelimbs could be that the cells are dividing faster in the forelimbs and this requires more DNA damage repair. More replications also mean more damage (errors) to the DNA.
* LOC107525399 - This is an unknown open reading frame for a gene. I tried to look up similar sequences in other species but also those sequences were unknown open reading frames. Unfortunately, I cannot draw any conclusions but maybe in the future someone will find a function for this reading frame.

## Possible Improvements

I have always been interested in epigenomics and the one thing I was looking forward to the most in this paper was the ChIP-seq analysis. In fact, it was the main reason why I picked the paper in the first place. Unfortunately, due to a lot of problems in the labs, I did not have time to run this part of the analysis. If I had more time I would **definitely** have wanted to do it. 

I am pretty sure that my results from SPAdes (and SOAPdenovo) could have been better by improving the assembly. I also found out later that I used a non-existing SPAdes parameter, *--mp1-s* where the *-s* tag does not exist for *--mp*. The program still ran without any complaints but I have no idea how the software interpreted this parameter.

I could also have ran Maker2 differently to see if I could find more. For instance, I could have trained SNAP just once or thrice instead of twice to see if I would get different results.

When it comes to the Wiki, I wish I had more time to explain which parameters I picked and why for the [Analyses](https://github.com/atandersson/GenomeAnalysis/wiki/Analyses) part. Luckily for me, the software tutorials/manuals still explain what each parameter does. This makes it possible to still see what I have done even though I can justify why.

## Ending Note

I have learnt that doing bioinformatics is far from an easy job. There are a multitude of softwares out there, none like the other. Even though the softwares do their job correctly, it is not easy knowing how to use it in the right way.

I also managed to grab the number one spot in terms of resources used throughout the course. I am still not sure whether I should feel ashamed for failing so many times or if I should be proud that I was determined to complete the project.

All in all, this course has definitely been a learning experience!

## Special Thanks

I would like to extend a thank you to my colleagues Carolina and Stella. They proved to be really useful in discussing and interpreting results as well as writing code together. I also want to thank the teaching assistants for writing the lab manual and helping me whenever I got stuck in the labs.