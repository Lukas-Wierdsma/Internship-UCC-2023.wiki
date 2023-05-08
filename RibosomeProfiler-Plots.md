Start date: 27/04  
After being introduced to the subject matter, the first task was creating plots in plots.py that could be used in the [RibosomeProfiler](https://github.com/JackCurragh/RibosomeProfiler) tool with the goal of having output similar to FastQC/MultiQC. The plots were generated using [plotly](https://plotly.com/python/). The modules for gathering the plot data were written separately in modules.py.  
A list of the modules/plots I wrote:
* Read Length Distribution (27/04)  
The first plot I made was a fairly easy one. The module for the data acquisition of this plot was already written by Jack (external supervisor), so it was as easy as inputting the data into a bar plot.
* Ligation Bias Distribution (28/04)  
The ligation bias uses the first n (default = 2) nucleotides and checks how many reads start with these nucleotides. This can help spot a ligation bias in the dataset.
* Nucleotide Composition (02/05)  
Nucleotide composition shows the distribution of each nucleotide per read number. This can reveal adapters and/or ligation biases.
* Triplet Periodicity (03/05)  
The triplet periodicity can showcase if a dataset contains good ribo-seq data as they should have reads that mostly fall in the same reading frame. The first version of this plot uses a simple calculation of the a-site position based on the start of the transcript.
* Updated Triplet Periodicity with global and individual scoring (05/05)  
To have a better overview, and set a step towards eventual automated QC-checks, a score parameter was added that calculates a score from 0 to 1. This was done on a global (all reads) and individual scale (all reads with the same read length).  
* Updated Triplet Periodicity with options to hide scoring and more (08/05)  
Giving the user options of hiding the individual scores or all scores. Will also implement a treshold for individual scoring so that read lengths with a low number of reads have hidden scores by default.
* Created modules for mRNA distribution plot (08/05)  
The first step of the plot required the combination of the read data (.bam) and the annotation data (.gff). The result is a merged dataframe where a function is applied that compares the A-site to the cds start/stop and assigns the mRNA category (5' lead, start/stop codon, CDS, 3' trailer).