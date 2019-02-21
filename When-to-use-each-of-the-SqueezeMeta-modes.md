SqueezeMeta can be run in three modes: sequential, coassembly and merged. 
Sequential mode treats separately each sample (specified in the samples file). Therefore, binning is not available with this mode, since the installed binning methods make use of the differential contig abundance in different samples. Coassembly mode creates a pool with all the reads from all the samples and assemble them together. Merged mode assembles eaxch sample separately, and then merges the resulting contigs to get a single coassembly.

When to use each of the three methods? 

Sequential mode if useful when you have just one sample, do not intend to compare results between samples, or have disparate samples where coassembly is not possible. The performance of this mode is usually lower than the other methods (see the SqueezeMeta paper in [Frontiers](https://www.frontiersin.org/articles/10.3389/fmicb.2018.03349) for an example) and you will lost the important binning information.

Coassembly mode is the recommended method when having more than one sample. Working simultaneously with all reads makes the assembly step to improve, and you will likely have nice contigs and nice bins. But often coassembly is computationally demanding. If you have several (big) samples, or not extensive computational resources, it is possible that the coassembly fails.

Merged mode can be used in these settings. It will probably provide less perfect results (for instance higher disparity values in contigs and bins, see again the SqueezeMeta paper), but it will have your work done. Sometimes this is the only way of being able to analyze a big set of metagenomes.

A final advice: when the run is finished, take a look at the mappingstats file. There you have the important information of how much each of the samples are represented in the assembly. If you see that the mapping percentages are low (let´s say below 50%), then you must be aware that most of your metagenomes are not actually represented in the analysis, because most of the reads failed to assemble. This can happen if the microbiome is very diverse, or if your sequencing depth is not deep enough. Or both. In that case, one possibility is to make a paralell analysis using the raw reads (see our latest paper comparing methods in [bioRxiv](https://www.biorxiv.org/content/10.1101/522292v1)). You can use the SqueezeMeta for reads for this task (available from version 0.5.0)

![A simple flow diagram for selecting SqueezeMeta modes](https://github.com/jtamames/SqueezeMeta/flux.png       )