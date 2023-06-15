The fifth week of my internship was focused on improving the performance, both on speed and memory usage. The highest priority at first was improving the memory as the tool was using upwards of 2.5GB of memory for one million reads. This meant that set-ups with low memory (such as a work computer) couldn't run more than a couple million reads. This isn't ideal as .bam files can include tens to hundreds of millions of reads, leading to only small fractions of the files being processed.  
* Pandas categories  
A first and mostly non-intrusive way to improve memory usage is to update the dataframes to use categories instead of objects.  

Parsing entire files can take a long time and consume a lot of memory. To this end, a number of different methods for file parsing were tested and compared.

- Pysam parsing

- Multiprocessed parsing

- Seperate sequence parsing

- Split bam parsing

- Oxbow parsing