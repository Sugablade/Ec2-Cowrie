# 01 - Security Group

*Date: 2026-12-01*
## Goal: Create a restricted security group to launch my EC2 instance so that no one except me may access the cloud-hosted VM while I'm setting it up. 

Every single inbound-rule is set to my IP (redacted for privacy reasons) for now in the setup phase. 
![Inbound-rules](../screenshots/Security-group1.png)
Outbound rules are completely open at this time so I'm able to install packages. 
![Outbound-rules](../screenshots/Security-group2.png)


## Next steps:

- Launch EC2 and document initial state of the virtual machine
- Connect from WSL and record the instance's starting state
- Move the real SSH to 22222
- Expose ports 22 and 23 once Cowrie is up and running
