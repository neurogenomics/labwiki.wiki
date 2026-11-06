> [!IMPORTANT]
> How to run a pipeline (connecting, pinning versions, what each run must leave behind, and logging to Seqera) is on [[Running pipelines on the HPC]]. This page lists the existing setups.

We have setup many commonly used pipelines on the RDS for use with HPC.

If you need to run a pipeline on a raw dataset, please try to re-use an existing setup. If one doesn't exist, please create one following the general convention outlined in this wiki page.

# General Structure
- All the pipelines and associated data lives in `/rds/general/user/$USER/projects/neurogenomics-lab/live/Data`
- For each pipeline, raw/input data is placed in `.../Data/<pipeline_folder>/raw_data/<raw_data_name>`
- Each pipeline setup may have slightly different instructions on how to run them. Please refer to the README in the pipeline folder.
- We aim to setup pipeline in a manner such that the output for each run is created in `.../Data/<pipeline_folder>/processed_data/<raw_Data_name>`

# Existing Pipeline Setups
> [!NOTE]
> This is not an exhaustive list of all the pipeline setups. If you find any other functional pipeline setup, or create one yourself, please add it to this list.

**Format:** `<pipeline-folder>` - `<pipeline>`
- `cutandtag` - `nfcore/cutandrun`
- `cutandrun` - `nfcore/cutandrun` (NEEDS UPDATE)
- `scTIP_seq` - `neurogenomics/jacquard` (the model setup: see its README and AGENTS.md)
- `tip_seq_new` - `neurogenomics/bulk-tipseq-pipeline` (nf-core/cutandrun dev + the lab's linear-dedup fix, Nextflow 25.10.2, scTIP_seq layout; see its README and AGENTS.md). Run scripts made before Nov 2026 still work: old-style calls go to `legacy/pipeline.sh` (HDash/cutandrun on Nextflow 23.10.0)
- `tip_seq` - `nf-core/cutandrun` (OLD SETUP, DO NOT RENAME/DELETE)
- `chip-seq-pipeline2` - `ENCODE-DCC/chip-seq-pipeline2`


# Tips
1. Launch the main/launcher script directly. This script has very little overhead as all it does it submit children jobs (responsible for the computing) and just tracks their status. Submitting launcher scripts as a PBS job can yield unexpected and ambiguous errors.

2. Launch the main/launcher script in a [Tmux](https://github.com/tmux/tmux/wiki) window. This will ensure that the script continues running even when you disconnect from the HPC and also makes it easier to connect back to the session.
    - Tmux is a power utility with lots of other uses and I would highly recommend anyone with significant work with shell/terminal to learn it.
    - Some pipeline scripts will launch the session inside a Tmux window for you automatically.

3. **Document!!** Please place a README file in every raw/input data folder you create with details such as the source of the data, some description, download date, the name of the downloader etc.

4. If confused, refer to the older runs as a reference when setting up your new run.