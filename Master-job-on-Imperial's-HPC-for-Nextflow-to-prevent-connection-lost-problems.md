Since Nextflow is ran on terminal directly (for instance, Nextflow run -xxx.nf) and there is no need to qsub anything. This is usually fine but for very long pipelines that needs a long wall time. A potential problem is that the ssh connection could be timed out. Therefore, a solution for this kind of problem, to use a create a [.pbs] script as a master job for nextflow. After you submit this to the HPC, the master job will run and Nextflow will then take care of job submissions etc, and there is no need to worry about ssh connection lost problems. You could still qstat to check all of your nextflow processes's status, whether they have ran or not etc. 
Sample .pbs master job file should look something like this: 

`#PBS -l walltime=00:30:00`

`#PBS -l select=1:ncpus=1:mem=2gb`

`module load nextflow/20.01.0`

`nextflow -C nextflow.config run example.nf `

Simply `qsub master_job.pbs`to the terminal and you are good to go. 