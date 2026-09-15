Follow the documentation here for the [Research Computer Cluster](https://washu.atlassian.net/wiki/spaces/EIKB/pages/2497970177/Research+Compute+Cluster+SLURM).       
The login link is great but it only gives you 1 hour access to the HPC. It will kick you out after running for exactly an hour.    
Another way to log in is through your terminal. Two terminal applications [iTerm2](https://iterm2.com/) for **Mac** and [MobaXterm](https://mobaxterm.mobatek.net/) for **Windows** have nice user interface as replacement for the built-in terminal on both systems. 

To log in, we do 
```bash
ssh netID@ssh-shell-3.engr.wustl.edu
```
Replace 'netID' with your own ID, and it will pop up a prompt to ask you enter password. The password should be your netID log in password. It won't show up any ***** or letters when typing, as a protection mechanism, but once you start typing, it is recording the password. 

Once you log into HPC, you will be on a login node in your home directory. 

**_Note #1!_** Please remember login node will only do easy maintenance jobs, like creating files and folders, writing scripts, moving files around, deleting and cleaning systems. **Do not run the actual computing jobs in the login node.** The RAM and CPUs in the login node do not support for computing. 

**_Note #2!_** The home directory is not a data storage place! There is only 10Gb in the home directory, it stored all the basic scripts needed to run the system. We do not put our data in it. 