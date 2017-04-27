## Internals

Main element of the application is the use of `System.Diagnostics.Process` objects to start/stop processes and to retrieve information about the resource usage.

Some syncronyzation issues are possible since processes are controlled by the user, so cannot be properly synchronized (unless the proper brain-computer interface is invented lol). So, in many cases getting the information about the processes should be wrapped into try/catch blocks and the catched exceptions are generally ignored.

The performance tracking is performed using a timer with 1s intervals. The simplest approach to retrieve the CPU etc info is using the `ManagementObjectSearcher` and `PerformanceCounter` classes. This approach should be optimized though because of the big CPU load - both by the process and the system (WMI load CPU when requests to ManagementObjectSearcher are done).

The system resource usage should be calculated for each of the child processes of a given process, and the list of child processes can be changed with time, so in the current scheme it's modified once in 10 seconds of if retrieving the info from the current list fails with exception.

Other issues and ongoing/planned modifications are listed in the [issues section](https://github.com/serdarkurbanov/ConsoleLauncher/issues).