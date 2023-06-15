# [RiboMetric Plots](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RiboMetric-Plots)
Start date: 27/04  
After being introduced to the subject matter, the first task was creating plots in plots.py that could be used in the [RiboMetric](https://github.com/JackCurragh/RiboMetric) tool with the goal of having output similar to FastQC/MultiQC. The plots were generated using [plotly](https://plotly.com/python/). The modules for gathering the plot data were written separately in modules.py.  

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
The first step of the plot required the combination of the read data (.bam) and the annotation data (.gff). The result is a merged dataframe where a function is applied that compares the A-site to the CDS start/stop and assigns the mRNA category (5' lead, start/stop codon, CDS, 3' trailer).

* Created plot and updated modules for mRNA distribution plot (09/05)  
Created a stacked bar plot and a line graph showcasing the different mRNA categories over read lengths. This can be used to see where in the transcript most of the reads fall. In good Ribo-seq data, the majority falls in CDS with some in the five leader and less in the three trailer. A number of reads should also align with the start/stop codon.  

* Metagene profile plot (10/05)  
I created a draft on the day before and finished it the the following the day. This plot show the proportion of reads depending on their distance to a point of interest, namely the start or stop codon. In good Ribo-seq data, this should lead up to the start codon and then show triplet periodicity.  

* Nucleotide Distribution plot (10/05)  
A plot very similar to the nucleotide composition plot but in stacked bars opposed to a line chart.  

* Logoplot implementation (11/05)  
Implemented a logoplot with WebLogo. This is a plot that shows the entropy of a set of sequences. With random sequences, this plots is nearly barren, but in cases where a nucleotide keeps appearing on the same spot, the letter will be visible with the height showing how often. This implementation required the use of subprocesses (command line interactions through Python) and temporary files using tempfile.  

* Metagene heatmap (11/05)  
A plot similar to the metagene profile but containing added information for the read length. The colour scale shows the amount of reads.  

* General plot and modules improvements (15/05 - 19/05)  
Added options to metagene plots and ligation bias to visualize both ends (start and stop codon for metagene, 5' & 3' for ligation bias) at the same time using subplots, added normalization to ligation bias using the background dinucleotide frequency of the reads, greatly increased nucleotide composition speed by replacing pandas operations with numpy operations and ligation bias (which now features negative values due to normalization) has negative values colored differently.  

* Metagene profile updates (13/06)  
While testing ways to improve A-site calculation, some improvement points for the metagene modules were noted. These include relative counts for the heatmap (as the colorscale looked messy with absolute counts), filling missing values and adding x-axis titles for subplots. A normalization across references was also tested, but ultimately scrapped (at least for the time being).