What computers the lab uses, what each is good for, and how to get access. Last reviewed: November 2026.

Connection details (machine names, addresses, accounts) are deliberately **not** on this wiki, because it is public. Once you have access, ask Hiru or Nathan for them.

| Platform | Run by | Good for | Scheduler | How to get access |
|---|---|---|---|---|
| **CX3** (Imperial HPC) | Imperial Research Computing Service (RCS) | Most pipelines (Nextflow, alignment, peak calling), large CPU jobs; lab data lives on the RDS project space | PBS Pro | Ask Nathan to add you to the lab's RCS project; see [[Computing]] and [[Running pipelines on the HPC]] |
| **CX3 GPUs** | RCS | GPU jobs up to 72 h on L40S 48 GB cards (a few A100 40 GB and RTX6000). The A40 cards are for JupyterHub only | PBS Pro, `gpu72` queue | Same as CX3; see [CX3 rules](#cx3-rules) |
| **HX2** (HeX2) | RCS | Large batches of GPU jobs on NVIDIA H200s; high-throughput CPU work | Slurm | Pilot, invitation only. Nathan requests HX2 for the lab's research group in [ReCAP](https://recap.rcs.ic.ac.uk) and adds you. Log in with your Imperial password (SSH keys are disabled). HX2 has its own storage with **no backups**: copy data in, copy results back to RDS. [RCS HX2 guide](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/pilot/hx2/) |
| **Lab private-cloud machines** | Imperial Data Science Institute (hardware and VMs); Hiru (setup, accounts) | Interactive work, RStudio, model development on two NVIDIA A100 80 GB machines, two large-memory CPU machines | None: shared interactive machines | Email Hiru (copy Nathan) with your Imperial ID, which machine type you need (GPU or CPU) and what for. On the Imperial network or VPN only |
| **Isambard-AI** (national AI Research Resource) | Bristol / UKRI | Very large GPU runs (GH200) | Slurm | Per-project awards; the lead applicant must be eligible (not a PhD student). Talk to Nathan before applying |
| **RDS** (Research Data Store) | RCS | Storing lab data and results (not compute) | n/a | Lab project space; see [[Computing]] |

## CX3 rules

- **GPUs.** Ask for `ngpus=1` in the `gpu72` queue and don't set `gpu_type`: CX3 gives you an L40S. Only pin a type if you need it, and then only `L40S`, `A100` or `RTX6000`. **A40 cards are for JupyterHub only.** A batch job that asks for one can never start, and RCS deletes it (this happened to two lab jobs in November 2026). In Nextflow, don't write `accelerator 1, type: 'A40'`.
- **Limits per user.** 500 CPUs and 12 GPUs running at once, 1000 jobs queued. One job can have at most 128 CPUs, 920 GB of memory and 72 h.
- **Stopping jobs.** `qstat -u $USER` lists your jobs; `qdel <job id>` cancels one. For a Nextflow run, stop the Nextflow process first (Ctrl-C in its tmux window): it cancels the jobs it submitted. Then check `qstat -u $USER` for anything left over.
- **Don't leave Nextflow waiting.** A Nextflow process left running on the login node after its jobs are gone keeps polling forever. Stop test runs when you've finished with them.
- **Emails from RCS.** If Research Computing writes to you about your jobs, reply the same day and tell Nathan. Help: the [RCS user guide](https://icl-rcs-user-guide.readthedocs.io/) and ICT's research computing support form.

## Rules for the shared lab machines

- Put everything (data, conda environments, pip caches, virtual environments) in `~/data`, not your home folder. The home drive is small and shared: if it fills, the machine stops working for everyone.
  Create conda environments with `conda create --prefix ~/data/conda-envs/<name>`.
- Nothing on these machines is backed up. Keep results on RDS.
- Do not store personal or identifiable data on them without checking with Nathan first.
- Never paste passwords, API keys or tokens into Slack or email. If you have, tell Hiru so it can be changed.
- Problems: post in the lab computing Slack channel. Hiru looks after the machines.

## Tracking runs

- Nextflow runs are logged to the lab's Seqera Platform workspace, `cx3` (see [[Running pipelines on the HPC]]). The lab has Seqera's Academic Program, so there is no limit on the number of lab members.
- Machine-learning training and scoring runs will be logged to the lab's Weights & Biases team (being set up, November 2026).

## Outdated pages

[[High Performance Workstations]] describes a workstation that is no longer in use; its general tips (Jupyter over SSH, mounting remote folders, TigerVNC) still apply to the current machines.
