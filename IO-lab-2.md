In this lab, we explored different SUDO commands and used them to explore the different IO port information we could gain through using them. 

The first command was IOTOP. IOTOP allows us to see the different root files read/write speeds, their location in the kernel, what's using them, and two other list types that I am unsure about. (swapin and command). This command is useful for troubleshooting since it can locate a specific disk or task that may be using too many resources. 

The next command we explored was SYSSTAT. This command shows your CPU's status starting with basic statistics about your CPU, then moving on to processes running on your CPU. SYSSTAT is useful because it can help identify if a program or component is stalling, if a program isn't being sent data, or if a program is being overloaded.

The third command we are looking at is IOPING. This command is used to show live latency in your IO. We can use this to troubleshoot by using the ping differences. If there is an absurd number then we know that the problem has something to do with information going through the IO ports and can narrow down where we have to look for problems.

The final command we are looking at is SYSBENCH. SYSBENCH is a command that allows you to test your RAM. We can use this information to see if a slow system is being caused by congestion in the communication between the  RAM and your motherboard or if the RAM is just overloaded. 