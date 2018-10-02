## Demo on PYNQ
 
Following are steps to implement your FIR11 HLS design on the PYNQ board. You will provide the input data (chirp signal) from the Notebook, and get the output from the PL on PYNQ. To do that, you must write a *host_fir.ipynb* program.

The specific things you must do in this section are:

* Download an appropriate image for your board from [PYNQ.io](http://www.pynq.io/) and write it to your SDCard ([instructions](https://pynq.readthedocs.io/en/latest/getting_started.html)).

* Go through [this](PYNQ-example) example and learn how to write an IP for PYNQ and interact with it.

* Implement your 11-tap FIR design on PYNQ board.

* Write a host program “host_fir.ipynb”. The expected output is as shown below:

![Final Plot](https://github.com/KastnerRG/pp4fpgas/blob/master/labs/images/demo1.png)
