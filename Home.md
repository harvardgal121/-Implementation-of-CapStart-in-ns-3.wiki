## Implementation of CapStart in ns-3

### Overview Of Capstart

Cap Start TCP is adaptive Slow Start scheme that consistently achieves fast TCP file transfer times regardless of high speed network scenario. The main component of CapStart is the estimation of the network capacity, and then tuning the transport protocol to deliver fast transfer times. It is essentially a  mechanism that allows selection of an appropriate slow start variant based on the network scenario (path capacity).

[CapStart - An Adaptive TCP Slow Start for High Speed Networks](http://nrlweb.cs.ucla.edu/publication/download/493/CavendishInternet09.pdf)

***

### WEEKLY PROGRESS

**WEEK 1**

* Studied the research paper of CapStart, and documented an analysis of the paper.
* Met the instructor to discuss the paper and resolve queries.

The link for the CapStart Analysis performed : [CapStart Analysis](https://docs.google.com/document/d/12ehWbV-C51RG0ekZ6cB35B9czmE9MsJ4904U8Kw46vA/edit?usp=sharing)

**WEEK 2**
* On the advice of the instructor, looked through other related research papers which emphasize on the mechanism used for Path Capacity Estimation.
* [CapProbe: A Simple and Accurate Capacity Estimation Technique](http://netlab.cs.ucla.edu/wiki/files/rohit2004sigcomm.pdf)
* [TCP Probe: A TCP with built-in Path Capacity Estimation](http://wons09.cs.ucla.edu/publication/download/341/tcpprobe_gi_2005.pdf)
* Understood the exact algorithm being used to calculate the path capacity.
* Identified major doubts with regard to implementation of the algorithm being used to estimate Path Capacity.
* Link for the doubts identified after discussion with the instructor - [Major Doubts](https://drive.google.com/open?id=1cjUIkvgxsVWhzBgNTPXA-rswgwTQrXpPb3fTbdbWz-M)

**WEEK 3**
* Re-read the paper to gain deeper insight into the algorithm used.
* [Pseudo code for path capacity estimation](https://drive.google.com/open?id=1iJOKiUrddxXHk88ARZSsEtKjX2YVKev38sFoKfc7xAE) 
* No progress made with question of finding the terminating condition of the algorithm.
* However some doubts have been rectified on reading the CapStart paper and TCP Probe paper.

**WEEK 4**
* All qualms regarding mechanism followed for paper implementation was finalized this week.
  
**WEEK 5**
* Visited our mentor - Bhanu Priya for further assistance with regard to implementation details in ns-3.
* Started looking into ns3 code specifically tcp-congestion-ops.cc, tcp-congestion-ops.h, and tcp-socket-base.
* Trivial doubts regarding ns3 were discussed with our mentor.
* The major concern in this week was the implementation of the packet pair technique in ns3 and how to go about it.
* Conclusion - PktsAcked() (a function invoked each time an ACK is received by the sender) was the function to be modified to incorporate packet pair technique.
* Gained approval from our mentor regarding the direction we were following regarding the above mentioned issue.

**WEEK 6**
* Starting writing code in ns-3
* The written was checked by Ankit and major implementation blunders were identified.
* An alternate method for the packet pair implementation was discussed.
* The code was modified to rectify the logical errors in the code.

**WEEK 7**
* Code for CapStart was successfully built.
* Generated gnuplots plots for two example programs - fifth.cc and tcp-variants-comparison.cc
* The topology of fifth.cc is a single point to point link. According to CapStart, this would be classified as a Path Exapnsion scenario, and the results must be the same as TCP New Reno's Slow Start - ![fifth.cc gnuplot](https://drive.google.com/open?id=0B-USWmGDh9GUd1pkY2hEcjU3S0U)
*When CapStart was run on the default configuration of tcp-variants-comparison.cc, the results we obtained were that of Limited Slow Start, indicating it was a Path Capacity Reduction scenario.
![tacp-variants-comparison.cc gnuplot](https://drive.google.com/open?id=0B-USWmGDh9GUbW5VR3REY2ZocG8)

![abcd](https://drive.google.com/open?id=0B-USWmGDh9GUbW5VR3REY2ZocG8)
