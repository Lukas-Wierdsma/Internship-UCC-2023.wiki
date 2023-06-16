# [Personal Development](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/Personal-development)

Hi! This page is not really about the development of RiboMetric, but contains some personal developments (i.e. new coding skills) and a couple of noteworthy events that happened during my internship.

#### Learning Outcomes:

* Python packages  
Here's a list of python packages (in no particular order) I grew familiar with:  
  * [Jinja2](https://pypi.org/project/Jinja2/)  
Generate HTML files based on a template through python (see [html-report.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/html_report.py) and [template.html](https://github.com/JackCurragh/RiboMetric/tree/main/RiboMetric/templates) or the code in this repository)
  * [Multiprocessing](https://pypi.org/project/multiprocessing/)  
Run code on multiple threads (see [file_parser.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/file_parser.py) and [bam_processing.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/bam_processing.py) or the code in this repository)
  * [Tempfile](https://docs.python.org/3/library/tempfile.html)  
Create temporary files and directories that get automatically deleted (see [file_parser.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/file_parser.py) and [bam_processing.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/bam_processing.py))  
  * [Pysam](https://pypi.org/project/pysam/)  
Parse SAM/BAM files in python (replaced with oxbow, see [File Parsing and Performance Optimization](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/File-Parsing-and-Performance-Optimization)).
  * [Plotly](https://plotly.com/)  
Create plots, comes with export options for interactive web (see [plots.py](https://github.com/JackCurragh/RiboMetric/blob/main/RiboMetric/plots.py)) 
  * And more..  

* General code improvements  
A lot of attention was put in improving my codes styling, keeping the function of the code clear while also trying to optimize it as much as possible.  

* Collaborative coding  
I put in more and more effort in making commits and pull requests informative, including comments and plots so that my supervisor could understand my thought process and what progress was being made.

####  Events:
* Laptop died (30/05)  
In the morning, I noticed that my laptop casing was bulging somewhat. Having seen and heard about these sorts of things before, I had no choice but to open my laptop to find that, indeed, my laptop battery had swollen. Not wanting to be a fire hazard to those around me, I disposed of it. I tried replacing the battery, but sadly it seems that somewhere in the process I either broke something while opening my laptop and removing the battery, or the swollen battery had caused the motherboard of my laptop to bend. Whatever the case, I was now laptopless..

* Presented for LAPTI (13/06)  
To share what I managed to accomplish in my internship and explain to new lab members what RiboMetric is, I presented the methods I used and some concerns I had regarding the optimization of the tool. This opened some discussion on some possibilities for the tool such as a server mode that prioritizes speed over memory efficiency. All in all, it was a good opportunity to engage more deeply in a research seminar and to get some outsider input into the project.