# [Code Tests](https://github.com/Lukas-Wierdsma/Internship-UCC-2023/wiki/Code-Tests)

Start date: 02/05  
An important part in handling changes to a larger project is knowing if everything still works or if your changes broke something. To this end, tests (using [pytest](https://docs.pytest.org/)) are crucial for controlling if everything in the project still works between push and pull requests. If it doesn't, the tests can provide a useful look into what went wrong and where. The only issue with tests is that they don't write themselves.

* First basic test (02/05)  
As an effort to learn the basics of pytest, I wrote a test that controlled the output of the read_frame_distribution, a_site_calculation and the ligation_bias_distribution modules, along with a dummy csv file containing fabricated data that was easy to control.  

* HTML output and nucleotide composition test (04/05)  
Another simple test that controlled whether or not the plots were outputting HTML code for the HTML report. Also added a test that controlled the output from the nucleotide_composition module.  

* Creating metagene and mRNA distribution tests and updating ligation bias test (16/05 - 17/05)  
With changes to the existing ligation_bias_distribution module, some tests needed to be updated. Metagene profiling and mRNA distribution also got new tests.

* Reworked sequence tests (30/05)  
With changes to the way sequences are handled, these tests needed to be reworked along with the test data.