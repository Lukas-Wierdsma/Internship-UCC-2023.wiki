# [RiboMetric Metrics](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RiboMetric-Metrics)
Start date: 15/05  
One of the main features of RiboMetric are the titular "Metrics"! The goal of these metrics is to provide a summary of the QC report and ease comparisons between different data sets.  

* CDS coverage metric (18/05)  
The CDS coverage metric checks how much of the CDS is covered by the reads. It comes with a few options, such as only checking in frame coverage and a threshold for the minimum number of reads required before a position of the CDS counts as covered (e.g. 3 reads need to be mapped to a specific position before that position counts) 

* CDS coverage optimization (22/05)  
After running memory profiler (see the page on [memory optimization](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/File-Parsing-and-Performance-Optimization) for more details), it became clear that CDS coverage was using a lot of memory and running pretty slow.The first iteration of CDS coverage made repeated use of the pandas 'df.groupby' method. As it turns out, this is a very memory intensive pandas operation, especially when grouping by multiple columns. A work-around for this is creating a 'group' column, combining the values of 2 columns and using that column instead. This eliminated the memory peak and reduced the time it took for the metric to complete.  

* Read length metric fix (09/06)  
The metric wasn't working as intended and always gave the same result, no matter the data. The reason for this was that it was using pandas df.quantiles in an incorrect way. By writing a support module that did what was required (get the quantile from value_counts and returning the associated read_length), the metric was fixed.  