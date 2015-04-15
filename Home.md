Welcome to the **CFX Python job scheduler** wiki.
***
***Idea/Goal:*** To be able to have a portable multi-platform ANSYS CFX job scheduler that is absolutely simple to deploy.

***
This program was originally created to :  
1. Seamlessly run/launch different ANSYS CFX simulations one after the other (FIFO, based on Windows dates), continuously and automatically  
2. To allow different priority levels for simulations, based on need  

It has been successfully run for a year as of today (13/04/2015), and allowed the team I work in to thoroughly rely on a mini cluster of 32 cores (4 computers). 6 months ago, another cluster of 4 computers (32 cores) was included, but run as a separate cluster, using the same program, with some modifications.

Currently- there are 4 levels of priority. From highest to lowest priority - they are listed below:  
X. Small Runs  
1. Priority    
2. Normal  
3. Long  

Python 2.7 was used, due to the extensive libraries available and the ease of learning, not to mention the possibility of easy expansion.
***


