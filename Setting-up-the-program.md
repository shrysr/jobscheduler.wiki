* At the moment,the input folder structure required for the program has to be manually set up. The user input for the paths are however, clearly set in the python code in the beginning of the program. This has to be automated and will be in the future.

![Folder Structure Image](https://cloud.githubusercontent.com/assets/11930484/7184949/9a0b1dcc-e47d-11e4-9742-1e871840c970.PNG)

* This program has been successfully tested in conjunction with the free version of [System Scheduler](http://www.splinterware.com/products/wincron.htm). System Scheduler basically launches a BAT script once every minute, which in turn calls the Python script.

1. Install the System Scheduler program (Or use any suitable task scheduler) in your machine.  
2. Open a Text editor and create  a BAT script to call the Python script (A template BAT script is provided)
3. Set up the path to the BAT script and the desired frequency of running, in System Scheduler.
4. Create the directory structure for the jobscheduler program to access and recognise.

