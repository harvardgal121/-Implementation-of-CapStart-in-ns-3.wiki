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
* Began meeting Bhanu for further assistance 
* Started looking into ns3 code specifically congestionops and socket-base.
* Trivial doubts regarding ns3 were discussed with bhanu.
* Major concern in this week was the implementation of the packet pair technique in ns3- how to go about it.
* Conclusion - PktsAcked was the function to be modified to incorporate packet pair technique.
* Gained approval from Bhanu regarding the direction we were following regarding the above mentioned issue.

**WEEK 6**
* Starting writing code in ns3
* The written was checked by Ankit and major implementation blunders were identified.
* An alternate method for the packet pair implementation was discussed.
* Modified code has been written and pushed into git as the first commit
* Limited Slow Start was also taken and incorporated into ours and the entire code was again pushed into github.