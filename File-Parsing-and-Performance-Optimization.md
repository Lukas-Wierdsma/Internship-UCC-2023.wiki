From the start of the fifth week, my focus shifted to improving the performance (both on speed and memory usage), alongside continual improvements to the contents of the report. The tool could hardly run more than a couple of millions reads as the wait times increased drastically for full files, sometimes taking hours with extremely high memory usage depending on the BAM file. One of the functions that saw the most improvements and iterations was the file parsing, but other functions and general changes also marked significant improvements in the performance. Memory and speed were tested in a variety of ways, but mostly with [Memory Profiler](https://pypi.org/project/memory-profiler/).

* Pandas categories (22/05)  
A first and mostly non-intrusive way to improve memory usage is to update the data frames to use categories instead of objects where possible. This works great, but comes with the caveat that this is a "fragile" data type, meaning that changes to the data frame can quickly cause it to revert back to objects which can cause memory spikes.

df with objects            |  df with categories
:-------------------------:|:-------------------------:
![objects](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/f5f0daa4-cef1-40c3-926f-48f7e1690ad3)  |  ![categorical1](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/148b07d1-1567-4d42-94cf-53ca2f667178)

* Numpy methods (22/05)  
Numpy is very optimized which means that replacing code written using pandas methods can increase the speed of the function while achieving the same result.

* Pysam parsing (23/05)  
The first method of parsing used a subprocess of samtools view and parsed the reads straight from the output. This proved to be faster in some cases, but after comparing it to [pysam](https://pypi.org/project/pysam/), it was clear that pysam performed better in most cases with about the same speed, but much better memory usage.

samtools view parsing      |  pysam parsing
:-------------------------:|:-------------------------:
![categorical2](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/2aeea7dd-5b42-4eb6-8d85-ba7b71f31872) | ![pysam-parsing1](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/assets/118811454/7ef46ccd-dcdc-4b46-b37c-911534be8656)

* Multiprocessed parsing (

- Seperate sequence parsing

- Split bam parsing

- Oxbow parsing