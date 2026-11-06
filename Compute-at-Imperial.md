What computers the lab uses, what each is good for, and how to get access. Last reviewed: November 2026.

Connection details (machine names, addresses, accounts) are deliberately **not** on this wiki, because it is public. Once you have access, ask Hiru or Nathan for them.

| Platform | Run by | Good for | Scheduler | How to get access |
|---|---|---|---|---|
| **CX3** (Imperial HPC) | Imperial Research Computing Service (RCS) | Most pipelines (Nextflow, alignment, peak calling), large CPU jobs; lab data lives on the RDS project space | PBS Pro | Ask Nathan to add you to the lab's RCS project; see [[Computing]] and [[Running pipelines on the HPC]] |
| **CX3 GPUs** | RCS | GPU jobs up to 72 h on L40S 48 GB cards (a few A100 40 GB and RTX6000) | PBS Pro, `gpu72` queue | Same as CX3; free tier with a per-user cap on concurrent GPUs |
| **HX2** (HeX2) | RCS | Large batches of GPU jobs on NVIDIA H200s; high-throughput CPU work | Slurm | Pilot, invitation only. Nathan requests HX2 for the lab's research group in [ReCAP](https://recap.rcs.ic.ac.uk) and adds you. Log in with your Imperial password (SSH keys are disabled). HX2 has its own storage with **no backups**: copy data in, copy results back to RDS. [RCS HX2 guide](https://icl-rcs-user-guide.readthedocs.io/en/latest/hpc/pilot/hx2/) |
| **Lab private-cloud machines** | Imperial Data Science Institute (hardware and VMs); Hiru (setup, accounts) | Interactive work, RStudio, model development on two NVIDIA A100 80 GB machines, two large-memory CPU machines | None: shared interactive machines | Email Hiru (copy Nathan) with your Imperial ID, which machine type you need (GPU or CPU) and what for. On the Imperial network or VPN only |
| **Isambard-AI** (national AI Research Resource) | Bristol / UKRI | Very large GPU runs (GH200) | Slurm | Per-project awards; the lead applicant must be eligible (not a PhD student). Talk to Nathan before applying |
| **RDS** (Research Data Store) | RCS | Storing lab data and results (not compute) | n/a | Lab project space; see [[Computing]] |

## Rules for the shared lab machines

- Put everything (data, conda environments, pip caches, virtual environments) in `~/data`, not your home folder. The home drive is small and shared: if it fills, the machine stops working for everyone.
  Create conda environments with `conda create --prefix ~/data/conda-envs/<name>`.
- Nothing on these machines is backed up. Keep results on RDS.
- Do not store personal or identifiable data on them without checking with Nathan first.
- Never paste passwords, API keys or tokens into Slack or email. If you have, tell Hiru so it can be changed.
- Problems: post in the lab computing Slack channel. Hiru looks after the machines.

## Tracking runs

- Nextflow runs are logged to the lab's Seqera Platform workspace (see [[Running pipelines on the HPC]]).
- Machine-learning training and scoring runs will be logged to the lab's Weights & Biases team (being set up, November 2026).

## Outdated pages

[[High Performance Workstations]] describes a workstation that is no longer in use; its general tips (Jupyter over SSH, mounting remote folders, TigerVNC) still apply to the current machines.
