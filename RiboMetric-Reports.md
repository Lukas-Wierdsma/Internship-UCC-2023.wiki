# [RiboMetric Reports](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RiboMetric-Reports)
Start date: 28/04  
The goal of the tool, as discussed in [RiboMetric Plots](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/RiboMetric-Plots), is to perform quality assessments on Ribo-seq data. At the end, a report should be created in HTML (and other file formats such as pdf). This HTML report is created using the python module [Jinja2](https://palletsprojects.com/p/jinja/), which allows one to add loops, statements and variables into an HTML file.  

* Creation of draft (28/04)  
As early test for importing the plotly plots into HTML, I hard coded raw HTML into python with plots.  

* First template (28/04)  
After familiarizing myself with jinja2, I recreated the HTML report with a template and script. Running the script with a .bam file gave a report containing all plots that were created up to that point for the provided .bam file.  

* Changed draft to function (03/05)  
As the goal is to run a command line too and not just one script, I changed the HTML report script so that it could be called from the main script, along with the other functions.  

* Added option for pdf conversion (04/05)  
The option to convert the HTML report to pdf was added with [xhtml2pdf](https://pypi.org/project/xhtml2pdf/). To achieve this, the html template had to be changed to be able to adapt to the output format, such as replacing the interactive plots (powered by JavaScript) with static images encoded in base64 and removing the navigation sidebar.  

* Added support for RibosomeProfiler logo(s) (05/05)  
Added a temporary logo with code that allows for quick swapping images.  

* General improvements to report, pdf report and json output (12/05 - 15/05)  
Improved image sizing for HTML and PDF, added favicon to HTML, and created option for JSON output. This needed some extra tuning later as some of the results in the JSON output were too big, taking up way too much space (121MB). By removing this overabundance of data, the total file size got reduced to much around 50KB.  

* CSV Metrics output (01/06)  
The final output type is a CSV-file which only contains the metrics with their scores. This can be used down-stream to compare experiments.  

* JSON input (09/06)  
The JSON output, besides giving raw data that could be processed down-stream, also gives the option of creating reports based on previous runs. By adding some checks and arguments, JSON output can now be used as input with the option to use the default config or the config that was used when generating the JSON.