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

***Current Pseudo Algorithm:***  
1. Have a scheduler tool to launch the python script every minute.  
2. On program launch, a 'scanning' flag is created and the script walks through a pre-defined set of folders one by one. (The first folder is the highest priority).   
3. In each folder, the available input files are listed as per the date of modification.   
4. The earliest input file in a folder is selected, moved to a working location and the file/run is then launched.  
5. When the run/simulation is finished, the script checks for the existence of a result and out file and moves the input and output files to a 'completed' location.  

![Flowchart](https://drive.google.com/open?id=0B3sjdlj9IJ6aQjZBTUxGa3RuYUE&authuser=0)

