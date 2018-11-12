<p> H-TCP is a loss-based algorithm, using additive-increase/multiplicative-decrease (AIMD) to control TCP's congestion window. It is one of many TCP Congestion Avoidance algorithm which seeks to increase the aggressiveness of TCP on high bandwidth-delay product (BDP) paths, while maintaining "TCP friendliness" for small BDP paths. H-TCP increases its aggressiveness (in particular, the rate of additive increase) as the time since the previous loss increases. This avoids the problem encountered by HSTCP and BIC TCP of making flows more aggressive if their windows are already large. Thus, new flows can be expected to converge to fairness faster under HTCP than HSTCP and BIC TCP.</p>   
H-TCP Algorithm is  implemented as follows:<br>
Let <br>
∆ i (k) --- > time since the last congestion event as experienced by source i<br>
B i ---> throughput achieved by source i immediately before a congestion event<br>

![ratio](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/rtt.png) 
-----> be the ratio of minimum and maximum RTT ’s as experienced by source.<br>
(a) On each acknowledgement set:<br>

![alpha](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/alpha.png)

 and then set<br>

![alpha1](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/beta.png)

(b) On each congestion event set :<br>

![](https://github.com/bltejaswi/validation-of-ns-3-implementation-of-H-TCP/blob/master/images/beta1.png)
