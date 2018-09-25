The steps are as follows.
1. Find out how many CPUs are available.
    * Press control-alt-del
    * Select “Start Task Manager”
    * Click the “Performance” Tab
    * The number of “CPU Usage History” graphs is the number of available processors (see Fig 1)
    * Do not close the task manager: you will need it again later.
2. Decide how many instances of MATLAB you want to run. Max should be # available processors minus 1, so the OS and windows tasks have some room to work. Personal experience suggests if you use more than half the available processors, performance decreases somewhat.
3. For each instance you want to run, create a separate folder with the GRNMAP software and input workbook of interest. This step is necessary to keep the multiple instances from interfering with each other’s execution.
4. Open a command window
     * Click the “windows start button”
     * In the search box, type “cmd” without the quotes
     * A command window (black background and a c:\users\<whoAreYou>> prompt) appears (see Fig 2)
5. Start a MATLAB instance.
     * Type “matlab –automation &” without the quotes
     * There will be a delay until the MATLAB instance starts
6. In the MATLAB window, change to the folder of your desired GRNMAP run
     * The MATLAB command looks like cd(‘c:\users\bfitz\documents\GRNMAP_run_01’) but requires the folder name you are using
     * Once the directory is set, type GRNmodel to start the run
7. Return to the Task Manager to assign the run to a CPU
     * Click the “Processes” tab on the Task Manager
     * Search the “Image Name” column for MATLAB (see Fig3)
     * Right-click on MATLAB.exe
     * Select “Set affinity…”
     * Click the “<All Processors>” check box to clear.
     * Now check “CPU 1” and click “OK” (see Fig 4)
8. Return to Steps 5-7 as needed
     * You don’t have to retype “matlab –automation &” – use the up arrow and hit return
     * In Step 6, navigate to the appropriate copy
     * In Step 7c, you will have multiple instances of MATLAB. Having started previous instances, the one with the smallest number in the “Memory” column should be the new one
     * In Step 7f, check the next unused processor
     * We are leaving CPU 0 open to take the Windows processing load.