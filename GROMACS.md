This command didn't work
```bash 
apptainer exec /engrfs/project/joshua.yuan/Haina/software/containers/gromacs.sif gmx mdrun -version
```
FATAL:   "gmx": executable file not found in $PATH

The image have multiple version, have to choose the one that match with the system. (ours is avx_512)
```bash
[haina.l@int36-1811 containers]$ apptainer exec /engrfs/project/joshua.yuan/Haina/software/containers/gromacs.sif ls -la /usr/local/gromacs/
total 0
drwxr-xr-x.  6 haina.l Domain Users 0 Aug  8  2023 .
drwxr-xr-x. 13 haina.l Domain Users 0 Aug  8  2023 ..
drwxr-xr-x.  6 haina.l Domain Users 0 Aug  8  2023 avx2_256
drwxr-xr-x.  6 haina.l Domain Users 0 Aug  8  2023 avx_256
drwxr-xr-x.  6 haina.l Domain Users 0 Aug  8  2023 avx_512
drwxr-xr-x.  6 haina.l Domain Users 0 Aug  8  2023 sse4.1
```

test GROMACS image
```bash
apptainer exec /engrfs/project/joshua.yuan/Haina/software/containers/gromacs.sif /usr/local/gromacs/avx_512/bin/gmx mdrun -version
```