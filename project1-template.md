# Project 1 Report Guidelines

## FIR11

* Submit your code (only source code for synthesis) and tcl script.

* Submit synthesis reports (.rpt file **and** .xml document files, located in a "<solution>/syn/report" folder).



## Demo (WES students only)

* Submit your code (only host code)

* Submit a screenshot of results

* Submit your bitstream

## FIR128

* For each "interesting" architecture:
    * Submit your code and tcl script
    * Submit synthesis reports (.rpt **and** .xml)
    * "Interesting" is imprecise, but it is often difficult to say definitively that one design is the best. Typically there are different designs that Pareto optimal. Any design that you discuss in answers to your questions should be submitted. Often one performs a lot of design space exploration by changing values, and this can lead to a lot of architectures, many of which are "bad" or "uninteresting". We don't need details on those. A good target is more than 5 and less than 20 "interesting" designs.
Your report should only include the answer to the questions. Please clearly indicate where each question is answered in your report.

For each question, explicitly mention which design(s) you used in your answers. You are asked to discuss different performance and resource metrics. Make sure that the method used to calculate the performance and resource metrics is clear. Throughput calculation methods are described below. It is typically best to report performance metrics in terms of seconds (or frequency = 1/seconds) rather than some other interval, e.g., clock cycles. 

You are strongly encouraged to use figures to explain an answer. Figure 1 and Figure 2 provide a typical way to compare different architectures. These are not the best figures, and can certainly be made better, but serve as a reference that can relatively easily be generated. You can also consider different figures, e.g., to provide an overview of a particular architecture or help explain how you determined the "best design" (i.e., your process of design space exploration). 



### Throughput Calculation

The throughput is reported in Hz using the formula from Equation 2. Note that you should use the "Estimated Clock Period (ns)" from HLS report instead of the specified clock period. The former is more accurate (though not totally accurate - to do that you must perform complete synthesis to bitstream) than the latter, which is the user-specified target rate clock period. Often the tools can do better than the estimated clock period. 

The throughput in Hertz can be calculated as:

** Throughput (Hz) = 1/(Clock Period (s)* #Clock Cycles).                           	(Eq. 1) **

The throughput in Mhz can be calculated as:

** Throughput (Mhz) = [1/(Clock Period (s)* #Clock Cycles)]*1/10^6
  		                        = 1000/(Clock Period(ns)*#Clock Cycles)                      (Eq. 2)  **

You should always present your results using units (Hz, KHz, MHz, etc.) that make “sense”. For example, you should not do 10000 Hz rather 10 KHz. Or not 0.02 MHz rather 20 KHz

### Example Figures

Figure 1 shows an example graph of resource usage for 8 designs. Figure 2 shows the performance of these 8 designs in terms of throughput.
   
![r1.png](https://bitbucket.org/repo/yrKGeR/images/2528549704-r1.png)

*Figure 1. Area results of different FIR designs. Note that these are only for reference and do not necessarily correspond exactly to results that you can/should obtain.*

![r2.png](https://bitbucket.org/repo/yrKGeR/images/234236237-r2.png)
 
*Figure 2. Example throughput results for different FIR designs. Note that these are only for reference and do not necessarily correspond exactly to results that you can/should obtain.*