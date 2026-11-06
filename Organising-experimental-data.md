This is the lab standard for naming, storing and recording wet-lab experiments and their data. Follow it so that every sample, file and result can be traced back to its experiment, by people and by the lab's tools. Files live in the shared OneDrive library **Skene lab - WB - Documents** (below, paths start there). Sequencing data lives on the HPC; see [[Running pipelines on the HPC]].

# 1. Experiment IDs

Every experiment starts in Labstep. Create the Labstep experiment first: Labstep gives it an ID such as `SK528`. Use that ID everywhere for that experiment.

- Every experiment gets an SK ID, including small tests and work that isn't run from a Labstep protocol. An empty Labstep experiment is enough. Don't start another numbering.
- Name the experiment `SKnnn-INITIALS-code`, for example `SK680-MM-sT`. The initials and experiment codes are listed in `Sequencing/Naming-scheme.xlsx`. Use the same name for the Labstep title, the OneDrive folder and the Novogene batch.

# 2. Sample names

Every sample is named after its experiment, with a two-digit sample number: `SKnnn-NN`, for example `SK680-01`, `SK680-02`, … `SK680-12`. Use exactly this name:

- on the tube;
- in the metadata sheet;
- in the sample table on the Labstep experiment page;
- in the TapeStation sample table;
- in qPCR runs;
- as the Novogene sub-library name, written `SK680_01` as in the Novogene SOP.

If a sample is split or taken at several stages, add the stage after the name: `SK680-01_cDNA`, `SK680-01_final`. Never name a sample only by its cell number, condition or well (`10k`, `CTCF`, `A1`). Put those in the metadata sheet.

# 3. Folder for each experiment

```
Data/Projects/<NN project>/<SKnnn-INITIALS-code>[_short description]/
  SKnnn - Metadata.xlsx            one row per sample, filled in before the first instrument run
  SKnnn - Experiment Summary.docx  aim, what was done, what came out
  TapeStation/                     TapeStation runs, as exported
  Qubit/                           SKnnn Qubit.xlsx
  qPCR/                            QuantStudio exports and the qPCR Quantification workbook
  Images/                          microscope, Onyx and gel images
  FACS/
  Counts/                          cell counter output
```

- `<NN project>` is the existing project folder, such as `01 Bulk TIP-Seq Optimisation`. Ask Nathan before making a new one.
- Use these subfolder names exactly, so that tools can find the files.
- Templates for the metadata sheet, summary, Qubit sheet and qPCR Quantification workbook are in `Data/_template-files/`. Always start from the template, and don't rename or remove its columns. Add columns if you need them.
- Add one line for the experiment to `Data/Projects/Lab-Experiments-overview.xlsx`.

# 4. Instrument data

- **TapeStation.** Name each sample with its sample name (section 2) before the run. Export the run into `TapeStation/`, keeping the raw file (`.HSD5000`, `.HSRNA`, `.gDNA` …) together with the export folder (CSV, PDF report and images). Copy the raw file to `Data/_wetlab_rawdata_backup/Tapestation/`.
- **qPCR.** Save the QuantStudio export and the qPCR Quantification workbook in `qPCR/`. Fill in the workbook's sample ID column with sample names. Copy the raw run file (`.eds`) to `Data/_wetlab_rawdata_backup/eds_files/`.
- **Qubit.** Record values in `SKnnn Qubit.xlsx` in `Qubit/`, one row per sample and one column per stage.
- **Images and counts.** Save them in `Images/` and `Counts/`, with the sample name in the file name where the instrument allows it.

# 5. Labstep

- Start the experiment page with a short introduction (aim and design) and a sample table: one row per sample, with its full sample name (section 2) and what was done to it.
- Attach the protocol you followed rather than pasting it, so that the exact version is recorded. If you change a step, update the protocol and write a change note saying why.
- Tick steps as you go: Labstep uses the ticks to record how long each step took.
- Record samples and reagents used from the inventory on the experiment, as in [[SOPs for recording and handling samples]].

# 6. Sequencing

Follow the Novogene submission SOP in `SOPs/`:

- the pooling plan and sample information form (SIF) go in `Sequencing/sample-pooling/<project>/`;
- what Novogene sends back (QC report, final report) goes in a folder named after the batch under `Sequencing/Novogene/`;
- the sequence data itself is downloaded to the HPC, as described in [[Running pipelines on the HPC]]. Note its location in a `README.txt` in the Novogene batch folder.

# 7. Before you finish an experiment

- [ ] Labstep experiment complete, with an introduction and sample table, protocols attached, steps ticked and changes noted
- [ ] Metadata sheet filled in, one row per sample
- [ ] Every file in the experiment folder, using the subfolder names above
- [ ] Raw TapeStation and qPCR files copied to `Data/_wetlab_rawdata_backup/`
- [ ] Experiment summary written
- [ ] Line added to `Lab-Experiments-overview.xlsx`
