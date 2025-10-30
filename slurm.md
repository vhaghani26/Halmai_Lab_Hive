# SLURM

This material was adapted from [Dr. C. Titus Brown's material](https://github.com/ngs-docs/2021-GGG298/tree/latest/Week9-Slurm_and_Farm_cluster_for_doing_analysis) and the [UC Davis Bioinformatics Core's SLURM workshop](https://ucdavis-bioinformatics-training.github.io/2023-October-Slurm-Seminar/cluster_training/intro).

[**SLURM**](https://slurm.schedmd.com/documentation.html) (**S**imple **L**inux **U**tility for **R**esource **M**anagement) is an open source workload manager that is commonly used on compute clusters. It handles allocating resources requested by batch scripts. 

## Table of Contents

* [Interactive SRUN Sessions](#interactive-srun-sessions)
* [SBATCH Scripts](#sbatch-scripts)
	* [SLURM Script Template](#slurm-script-template)
* [Managing Jobs](#managing-jobs)
	* [Monitor Jobs with `squeue`](#monitor-jobs-with-squeue)
	* [Cancel Jobs with `scancel`](#cancel-jobs-with-scancel)
	
## Interactive SRUN Sessions

Interactive sessions allow you to work on computers that aren't the login/head node. Essentially you can do everything you've done at the command line interface on the cluster.  To request and launch a basic interactive session that will last for two hours use the following:

```
srun --time=02:00:00 --pty /bin/bash
```

Pay close attention to the time you give to yourself using `srun`! SLURM will terminate the session immediately at the end of the allotted time. It, sadly, doesn't care if you are 99.99% of the way through your analysis :(

Also, you can request more/different resources by using to following flags:
* `--mem=<number>Gb` - request a certain amount of memory
* `-c <number>` - request a certain number of CPUs
* `--pty R` - request an interactive R session
* `--account` - specifies the account; (e.g. `publicgrp`)

Please note that resources available to you will be listed upon log in, so you may request accordingly. Any of the options you add should come before the `--pty` argument:

```
srun --time=00:05:00 --mem=4Gb --account publicgrp --partition low --pty /bin/bash
```

Once you are done your `srun` session, type `exit` so that the resources can be used by someone else since you are no longer using them. This is the nice thing to do!

## SBATCH Scripts

Batch job scripts (also known as job scripts) are scripts that contain `#!/bin/bash` at the beginning of each script and are submitted to the SLURM workload manager by using `sbatch`. They are scripts that contain code usually written in `bash`. We can use most commands (and a few more) that we would use at the command line within our `sbatch` scripts:

- The **partition** we would like to use for our job (this will also entail the _priority_ in which our job is submitted). We can request a partition by using the following flag: `-p {name_of_partition}`
- The **memory** required to run our job. We can request a specified amount of time with the following flag: `--mem={number}Gb`
- We can have SLURM **mail** us updates about our job, such as when it starts(`BEGIN`), ends(`END`), if it fails(`FAIL`) or all of the above (`ALL`). There are many other mail-type arguments: REQUEUE, ALL, TIME_LIMIT, TIME_LIMIT_90 (reached 90 percent of time limit), TIME_LIMIT_80 (reached 80 percent of time limit), TIME_LIMIT_50 (reached 50 percent of time limit) and ARRAY_TASKS. We can request SLURM emails us with the following flags: `--mail-user={your_email} --mail-type={argument}`
- We can also give jobs specific **names**. To name your job use: `-J {job_name}` Be careful, as there is a limit to the number of characters your job name can be.
- SLURM automatically generates **output scripts** where all of the output from commands run from the script are printed to. These will take the form as `slurm-12345.out` where 12345 is an identifying number (the job ID, by default!) SLURM assigns to the file. We can change this to any output file name we want. To specify the name of your output file use `-o {file_name}.out`
- SLURM can generate **error files**, where all of the errors from the script are printed to. We can ask SLURM to create err files and name them with `-e {file_name}.err`

When we submit a script to SLURM it is considered a _job_ and gets a unique `job_ID` assigned to it. Jobs can be submitted to SLURM with the `sbatch` command:

```
sbatch {your_script}.slurm
```

You will see your job was successfully submitted and will be given an associated Job ID number: `Submitted batch job {job_id}`. To submit the job, you can write a SLURM script and submit it.

#### SLURM Script Template

```
#!/bin/bash
#
#SBATCH -J job_name		                                            # Name for job
#SBATCH --mail-user=vhaghani@health.ucdavis.edu                     # User email to receive updates
#SBATCH --mail-type=ALL                                             # Get an email when the job begins, ends, or if it fails
#SBATCH -p low		                                                # Partition, or queue, to assign to
#SBATCH -o job_name.j%j.out              		                    # File to write STDOUT to
#SBATCH -e job_name.j%j.err                  		                # File to write error output to
#SBATCH -N 1                                                        # Number of nodes/computers
#SBATCH -n 1                                                        # Number of cores
#SBATCH -c 8                                                        # Eight cores per task
#SBATCH -t 72:00:00                                                 # Ask for no more than 72 hours
#SBATCH --mem=6gb                                                   # Ask for no more than 6 GB of memory
#SBATCH --chdir=/quobyte/jhalmaigrp/Viki/my_project_directory	    # Directory I want the job to run in

##############################
# Activate Conda Environment #
##############################

# Load conda
module load conda

#  Source the Conda shell function loader
source /cvmfs/hpc.ucdavis.edu/sw/conda/root/etc/profile.d/conda.sh

# Activate your conda environment
conda activate {path to environment}

#################
# Your Commands #
#################

# Run your commands
{your_commands_go_here}

###################
## Documentation ##
###################

# Print out various information about the job
env | grep SLURM                                               # Print out values of the current jobs SLURM environment variables

scontrol show job ${SLURM_JOB_ID}                              # Print out final statistics about resource uses before job exits

sstat --format 'JobID,MaxRSS,AveCPU' -P ${SLURM_JOB_ID}.batch
```
 
Depending on your text editor, you may get an error about DOS line breaks. If so, run `dos2unix {filename}`.
 
## Managing Jobs

### Monitor Jobs with `squeue`

We can look at the status of any job SLURM is handling by using `squeue`. This will output a list of **ALL** the jobs currently submitted to SLURM. Often we won't be able to scroll through the list to find our job(s). So, in order to only see your own job(s) we can specify a **username**:

If you don't know your username, you can find it in a couple of ways: `whoami` or `echo $USER`.

We can use the output of this to see the status of the jobs associated with a particular username (yours or another user's can be displayed):

```
squeue -u {username}
```

If you don't care about other people's jobs, you can also just use the `--me` flag instead of `-u {username}` like so:

```
squeue --me
```

We can also expand our view to show the full rule name (the default is 8 characters long, which is too short for my uses at times). It also displays how long a job has been running next to the time limit. As such, I find this more informative than the above command:

```
squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %.10a %.10R" --me
```

**Tip**: You can add the following to your `~/.profile`:

```
alias squeue_me='squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %.10a %.10R" --me'
```

Then if you just run `squeue_me` it will be beautifully tailored to your own jobs.

#### Cancel Jobs with `scancel`

To cancel a single job you can specify the `JOBID`

```
scancel {job_ID}
```

To cancel all of the jobs that belong to you, use the `-u`flag.

```
scancel -u {username}
```