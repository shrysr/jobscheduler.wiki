***Current Pseudo Algorithm:***  
1. Have a scheduler tool to launch the python script every minute.  
2. On program launch, a 'scanning' flag is created and the script walks through a pre-defined set of folders one by one. (The first folder is the highest priority).   
3. In each folder, the available input files are listed as per the date of modification.   
4. The earliest input file in a folder is selected, moved to a working location and the file/run is then launched.  
5. When the run/simulation is finished, the script checks for the existence of a result and out file and moves the input and output files to a 'completed' location.  

![Flowchart](https://cloud.githubusercontent.com/assets/11930484/7185008/f14ec390-e47d-11e4-84dd-e56cfadb6704.png)
