# Job Submission on Alliance Canada and Hydra (Using Slurm)

Alliance Canada and Hydra use the Slurm Workload Manager for job scheduling. Below are useful links and example scripts.

## Useful Links

- [Running Jobs @ Alliance Documentation](https://docs.alliancecan.ca/wiki/Running_jobs)
- [Slurm-PBS Conversion Cheat Sheet](https://hpcc.umd.edu/hpcc/help/slurmenv.html)

## Example Slurm Script

```bash
#!/bin/bash
#SBATCH --job-name=script
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=24GB
#SBATCH --time=8:00:00
#SBATCH --array=1-22
#SBATCH --output=./log/output.%j.out
#SBATCH --error=./log/output.%j.err

cd $SLURM_SUBMIT_DIR
chr=${SLURM_ARRAY_TASK_ID}

# Your commands go here
echo "Processing chromosome ${chr}"
```
## Example PBS Script
```
#!/bin/bash
#PBS -N script
#PBS -o log/${PBS_JOBNAME}.o${PBS_JOBID}
#PBS -e log/${PBS_JOBNAME}.e${PBS_JOBID}
#PBS -l walltime=6:00:00
#PBS -l nodes=1:ppn=1
#PBS -l mem=24G
#PBS -l vmem=24G
#PBS -t 1-22

cd ${PBS_O_WORKDIR}
chr=${PBS_ARRAYID}

# Your commands go here
echo "Processing chromosome ${chr}"
```