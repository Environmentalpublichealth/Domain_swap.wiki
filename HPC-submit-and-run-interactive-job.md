Working route
```bash
/engrfs/project/joshua.yuan/Haina
```

run an interactive job
```bash
srun -p general-cpu -c 4 -J my_job_name -A engr-lab-piname --pty /bin/bash
```


submit batch jobs (direct to the folder where the file will be generated when doing a job submit!)
```bash
#!/bin/bash
#SBATCH -p general-cpu
#SBATCH -A engr-lab-piname
#SBATCH -c 8
#SBATCH -N 1
#SBATCH -J my_job_name
#SBATCH --output=log_%j.txt
#SBATCH --error=err_%j.txt
#SBATCH --mail-type=ALL

echo Running on host: $hostname
cd /engrfs/project/piname/my_work
./my_program 
```
