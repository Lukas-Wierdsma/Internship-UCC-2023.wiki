The main focus of my internship was developing the RiboMetric tool. The skeleton for the tool was made in advance, so it could run from the command line with some arguments and a file parser for BAM files. An example module was also prepared (read length distribution), the lay-out of which I could use as a blueprint for future functions. Some general updates for the tool can be found here, for more detailed notes, see the subtopics in the sidebar.

* Started work on [RibosomeProfiler](https://github.com/JackCurragh/RibosomeProfiler) (27/04)
  * Started work on [QC plots](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RibosomeProfiler-plots) (27/04)
  * Started work on [(HTML) report](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/HTML-report-of-RibosomeProfiler) (28/04)

* Code style guide PEP8 (02/05)  
Starting from here, the code tries to follow PEP8 to make the code easier to parse for users and developers alike. This was first done using [black](https://pypi.org/project/black/) (an automation tool for PEP8 compliance), but after noticing that it sometimes makes things harder to read, it was done manually, using [flake8](https://flake8.pycqa.org/en/latest/) to check any style issues.

* Fully functional report from command line tool (04/05)  
Jack (my external supervisor) had pushed the tool to [PyPI](https://pypi.org/project/RibosomeProfiler/) which enabled quick and easy installation of the tool. With some adjustments to the structure of the main script, HTML reports could be generated from the 'RibosomeProfiler' command with a BAM file as input. Additionally, an expanding list of options is available in a config YAML file, which allows the user to easily tune how RiboMetric runs.

* Familiarizing with \_main\_ and fixing broken references (05/05)  
The tool boasts different modes of running depending on the amount of input provided. The tool can be run with just a .bam file as input, but can give more and better information when also supplied with a .gff file or fasta data.  

* Changed project name to [RiboMetric](https://github.com/JackCurragh/RiboMetrics) (15/05)  
After a previous discussion with Pavel and Jack, the name 'RibosomeProfiler' didn't seem to fit the goal of the project any longer. The tool wasn't "Profiling" Ribo-seq data, but rather providing meta information. The new goal was to create different metrics for every plot that can be used to give a summary. A research question then also popped up: Are the different QC elements correlated to each other? The changing of the project name meant changing the code and file names, which didn't take all too long.  

* Update to config parsing (31/05)  
By adding the arguments to the config, users can easily set a default value (i.e. for number of threads). These config arguments are overwritten when the argument is called in the command line.