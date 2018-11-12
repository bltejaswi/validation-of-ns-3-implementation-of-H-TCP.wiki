<b>Running of Iperf example:</b><br>
After successful installation of dce,an example is runned following the below steps:
* Go to dce/source/ns-3-dce
* Run this command ./waf --run  [example]
* The above command is to build the example.
* Inorder to check the output the following is to be done
* After building the example,based on topology few files would be generated.Running them as given below would show the output.
* cat files-0/var/log/*/stdout.
* Below is the screenshot of output produced for dce-iperf.cc  example

![iperf](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/iperf.png)


![iperf2](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/iperf2.png)

Later we learnt to build a 3 node topology and then tried 4 node (2 routers  one sender and one receiver).