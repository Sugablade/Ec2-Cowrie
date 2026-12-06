# 02 - Successful Connection & Initial State
*Date: 2026-12-06*

## Goal: Verify connectivity using WSL and document initial state

Before actually connecting to the instance, a windows machine makes some aspects of this project difficult, so I downloaded WSL to use SSH and work with a Linux distro. <br>
The key is currently installed onto my main machine, so I needed to copy it to my WSL instance for accessibility. To start, I made a hidden directory called ".SSH".
![SSH directory](../Screenshots/Terminal-1.png)
(Used ls -la here to list the hidden directories) <br>
Ran into a bit of a trouble here when trying to figure out the exact path of the key, so I ran wslpath to figure out exactly where it was.
![Copying](../Screenshots/Terminal-2.png)
Now, to make the file unreadable to anyone but the creator, which is me, I changed the file permissions to be 400 and verified that the command applied.
![Permission Modification](../Screenshots/Terminal-3.png)
Finally, everything is all setup for me to connect, now all that's left to do is to actually connect to the instance. 
![Successful Connection!](../Screenshots/Terminal-4.png)
Successfully connected! 
Now I will document the initial state of the machine, and to prepare it for the next steps, I will update the packages and check the versions of different dependencies.
![Initial State](../Screenshots/Terminal-5.png)
(A note on one of the commands I issued: sudo ss -nltp lists all the services our host offers with the flags specifying the format of the output (numerically, listening sockets, TCP only, and the process owners), which in this case should just be 22. All other interfaces should just be loopbacks.)



## Next steps:

- Move the real SSH to 22222
- Expose ports 22 and 23 once Cowrie is up and running
