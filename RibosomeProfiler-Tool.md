Creation of a tool...

* Started work on [RibosomeProfiler](https://github.com/JackCurragh/RibosomeProfiler) (27/04)
  * Started work on [QC plots](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RibosomeProfiler-plots) (27/04)
  * Started work on [(HTML) report](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/HTML-report-of-RibosomeProfiler) (28/04)
* Fully functional report from command line tool (04/05)  
Jack (my external supervisor) had pushed the tool to [PyPI](https://pypi.org/project/RibosomeProfiler/) which enabled quick and easy installation of the tool. With some adjustments to the structure of the main script, HTML reports could be generated from the 'RibosomeProfiler' command with .bam file as input.
* Familiarizing with \_main\_ and fixing broken references (05/05)  
The tool boasts different modes of running depending on the amount of input provided. The tool can be run with just a .bam file as input, but can give more and better information when also supplied with a .gff file or fasta data.