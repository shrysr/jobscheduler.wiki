# Running multiple clusters in tandem, without a race condition

Upto 2 clusters have been tested with this program, for over 6 months as of today.

This simply means that 2 instances of the program are running in 2 master nodes. Each master node has the System Scheduler software installed, and is triggering the script to scan input locations.

However, the scripts of the individual programs have to be modified to include characteristics that make them unique. This is done via flags, as explained below.

*Solving the Race Condition: 
When the input location is common, a race condition is likely, where the same input file is taken by both the programs. Assume there are 2 clusters, CL1 and CL2 :  
  
A "scanning flag", a text file is created in the admin folder, and given a particular name, say with an _CL1 , with CL meaning Cluster 1. This flag is created at the start of the program and is deleted just before the start of the simulation.  
  
Cluster 2 script is modified so as to scan for the flag having a suffix of '_CL1' in the admin folder. If the  flag exists, then then the cluster 2 program pauses for 15 seconds.

