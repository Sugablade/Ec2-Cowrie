# 02 - EC2 Launch & Initial State
*Date: 2026-12-05*

## Goal: Launch EC2

Here, I've set the instance to use my previous RSA public-key.
![Access-Key](../Screenshots/Launch-1.png)
Implementing the EC2 instance so that it uses my previously created security group with 16 GB of storage since logs will fill up an 8 GB one relatively quickly.
![Security-Group & Storage](../Screenshots/Launch-2.png) <br>
One note on my configuration decisions: I chose ubuntu 24.04 knowing that it isn't the latest version. Cowrie sometimes lag behind new ubuntu distributions, and I wanted maximum compatibility. <br>
Here's the summary: <br>
![Summary](../Screenshots/Launch-3.png)


## Next steps:

- Connect from WSL and record the instance's starting state
- Move the real SSH to 22222
- Expose ports 22 and 23 once Cowrie is up and running
