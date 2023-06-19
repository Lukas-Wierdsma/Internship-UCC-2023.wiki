# [File Parsing and Performance Optimization](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/File-Parsing-and-Performance-Optimization)
Start date: 19/05  
From the start of the fifth week, my focus shifted to improving the performance (both on speed and memory usage), alongside continual improvements to the contents of the report. The tool could hardly run more than a couple of millions reads as the wait times increased drastically for full files, sometimes taking hours with extremely high memory usage depending on the BAM file. One of the functions that saw the most improvements and iterations was the file parsing, but other functions and general changes also marked significant improvements in the performance. Memory and speed were tested in a variety of ways, but mostly with [Memory Profiler](https://pypi.org/project/memory-profiler/). The plots on this page were also created with this package (Right click, open in new tab for a better view).

* Pandas categories (22/05)  
A first and mostly non-intrusive way to improve memory usage is to update the data frames to use categories instead of objects where possible. This works great, but comes with the caveat that this is a "fragile" data type, meaning that changes to the data frame can quickly cause it to revert back to objects which can cause memory spikes.

df with objects (1M reads)            |  df with categories (1M reads)
:-------------------------:|:-------------------------:
![objects](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/f5f0daa4-cef1-40c3-926f-48f7e1690ad3)  |  ![categorical1](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/148b07d1-1567-4d42-94cf-53ca2f667178)

* Numpy methods (22/05)  
Numpy is very optimized which means that replacing code written using pandas methods can increase the speed of the function while achieving the same result.

* Pysam parsing (23/05)  
The first method of parsing used a subprocess of samtools view and parsed the reads straight from the output. This proved to be faster in some cases, but after comparing it to [pysam](https://pypi.org/project/pysam/), it was clear that pysam performed better in most cases with about the same speed, but much better memory usage.

Samtools view parsing (1M reads)     |  Pysam parsing (1M reads)
:-------------------------:|:-------------------------:
![categorical2](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/2aeea7dd-5b42-4eb6-8d85-ba7b71f31872) | ![pysam-parsing1](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/7ef46ccd-dcdc-4b46-b37c-911534be8656)

* Multiprocessed and separated sequence parsing (23/05 - 24/05)  
Another step into improving the speed and memory was using multiprocessing to parse the data. The current method gathered a list of dict containing individual reads iteratively and at the end parsed this into a single data frame. With multiprocessing, the list could be converted to a data frame periodically without stopping the iteration over the reads, combining the individual batches at the end. This didn't show a a significant speed improvement, but did reduce the memory usage.

single process (5M reads)  |  multiprocessed (5M reads)
:-------------------------:|:-------------------------:
![singleprocess-5mil](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/256a4b24-b763-4da0-956d-ee96da799f86) | ![multiprocess-fixedpeak-5mil](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/93dcf1c5-bff8-4266-a4fa-e2c5695039be)


* Seperate sequence parsing (24/05 - 29/05)  
The next target for memory optimization was sequence data. Because of its nature, these were millions of unique strings (objects in data frames) which means they couldn't be categorized. To combat this, full sequences were removed from the data frame, only keeping the first and last dinucleotides (converted to categorical values). The full sequences are instead converted into a 3d binary array, from which the nucleotide composition and dinucleotide background frequency are calculated. By multiprocessing this, we can see an improvement in speed and memory usage as slow modules such nucleotide composition can be skipped.

sequences included         |  sequences separated
:-------------------------:|:-------------------------:
![multiprocess-10mil-example](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/a941dd48-fad5-4b05-9f1e-6c39c795f5c8) | ![seperate_sequencing-10mil](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/0313c46b-15a7-4e3c-8eb6-db220f17beda)

* Split bam parsing (02/06)  
After discussing and experimenting updates to file parsing with my supervisor I got to work on the next iterations. When parsing, we wanted to be able to split BAM files by read count. This proved rather difficult however, as manual splitting the file (even SAM files) caused issues with missing headings and EOF (End Of File) markers, even after trying to manually add them. Transcriptome mapped reads also couldn't be split by chromosome number. The solution we came up was used samtools idxstats which returns the reference names and the reads mapped to this reference. Using this, we can create temporary BED files as filters for samtools view, the results of which can be put in temporary BAM files. This allows us to parse multiple files at the same time using multiprocessing.

* Oxbow parsing (02/06 - 07/06)  
[Oxbow](https://lifeinbytes.substack.com/p/breaking-out-of-bioinformatic-data-silos), utilizing [Apache Arrow](https://arrow.apache.org/), a language-independent columnar memory format that uses memory-mapping (or maybe magic, we're not sure), can quickly parse BAM files into apache arrow objects, which in turn can be transformed into pandas read frames. This opens up the possibility to greatly speed up the file parsing, allowing full files to be parsed in mere minutes compared to an hour or so.

Pysam parsing (10M reads)  | Oxbow parsing (10M reads) | Oxbow parsing (65M reads)
:-------------------------:|:-------------------------:|:-------------------------:
![seperate_sequencing-10mil](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/e4a2ce1e-163b-4c72-9ea1-2852a51215d5) | ![oxbow-10M-reads](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/b0c72251-b858-40b3-983e-de3246ca634d) | ![dynamic-batch-p8](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/2ebeff96-c99c-4eb3-9fd3-899d0c1ef8b1)

* Server mode and dynamic batches (14/06 - 15/06)  
Following some new ideas from the research seminar (13/06), a server mode was created that prioritizes speed over memory usage. Unfortunately, it proved to be significantly slower than the regular mode. Another speed-up attempt was made by making the batch_size (number of reads parsed per process) dynamically change depending on the provided threads. This ensures that only one group of processes need to be ran.

* Multiprocessing prepare mode (08/06 & 16/06 - 19/06)  
Preparing large annotation files (i.e. gencode v43 gff3) can take a long time (25min). A first attempt to speed this up didn't really amount to anything as I hadn't figured out what was going so slow (subsetting of information). A second attempt got closer with file splitting, but the output wasn't the same and likely provided wrong data. The final attempt ended in great succes by splitting the dataframe after gffpandas parsing. This needs some extra effort as just splitting the file will lead to errors, so all rows belonging to one transcript id need to be kept together. This brought the time down to a mere 3 minutes with 8 threads.