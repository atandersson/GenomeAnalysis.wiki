It may not be required, but it is good practise to always validate the results after each step of a project pipeline and DNA Assembly Validation is no exception. There are some tools out there to validate the results of an assembly and I decided to use just one of them.

---

[MUMmer](http://mummer.sourceforge.net/manual/) is a software that visualizes how good the results from an assembly is compared to a reference genome using a graph. Luckily for me, there was a reference genome available for me, but this is usually not the case when doing a *de novo* assembly. First I tried to run both my SOAPdenovo and SPAdes assemblies against the reference genome but the results was just a plot with what seemed to be randomly scattered dots (it was not actually random, but there was no clear pattern). I then tried to run NUCmer (which is also a part of the MUMmer software) and the results for both SOAPdenovo and SPAdes looked more promising.

Code for running NUCmer followed by MUMmer can be found [here](https://github.com/atandersson/GenomeAnalysis/blob/master/code/sbatch_5_soapdenovo_validation_wgs.sh) for SOAPdenovo and [here]() for SPAdes.