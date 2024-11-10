Alliance Canada and hydra uses the Slurm Workload Manager.  

Useful Links:  
Running jobs@Alliance Doc: https://docs.alliancecan.ca/wiki/Running_jobs  
Cheat Sheet for Slurm-PBS conversion: https://hpcc.umd.edu/hpcc/help/slurmenv.html

Example slurm script:  
`#!/bin/bash
#SBATCH --job-name=script
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=24GB
#SBATCH -t 8:00:00
#SBATCH --array=1-22
#SBATCH -o ./log/output.%j.out
#SBATCH -e ./log/output.%j.err

cd $SLURM_SUBMIT_DIR
chr=${SLURM_ARRAY_TASK_ID}`

Example PBS script:
`#!/bin/bash
#PBS -N script
#PBS -o log/${PBS_JOBNAME}.o${PBS_JOBID}
#PBS -e log/${PBS_JOBNAME}.e${PBS_JOBID}
#PBS -l walltime=6:00:00
#PBS -l nodes=1:ppn=1
#PBS -l mem=24G
#PBS -l vmem=24G
#PBS -t 1-22

cd ${PBS_O_WORKDIR}
chr=${$PBS_TASK_ID}`