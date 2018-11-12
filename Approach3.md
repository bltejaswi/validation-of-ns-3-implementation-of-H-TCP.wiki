
<b>Parameters :</b>
* Bandwidth between node and router : 150 Mbps<br>
* Bandwidth between router and router : 150 Mbps<br>
* Delay between two routers : 0.00075ms<br>
* Delay between node A and router : 0.00025ms<br>
* Delay between node B and router : 0.0001ms<br>
* Delay between node C and router : 0.00005ms<br>
* Delay between node D and router : 0.000025ms<br>
* Delay between node E and router : 0.000005ms<br>
* QueueSizeValue :666p<br>
* PRR is enabled.<br>
* Disabled fack,dsack,rack in linux as they are not implemented in ns3.<br>
* Disabled sack<br>
<h3>Graphs Obtained :</h3>
<b>CwndA</b>

![CwndA](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/CwndA.png)

<b>CwndB</b>

![CwndB](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/CwndB.png)

<b>CwndC</b>

![CwndC](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/CwndC.png)

<b>CwndD</b>

![CwndD](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/CwndD.png)

<b>CwndE</b>

![CwndE](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/CwndE.png)

<b>Queue Comparision</b>

![Queue Comparision](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/disable-sack/Queue%20comparison.png)

As the results are not so good when we disabled sack,we enabled it.
