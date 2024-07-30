# Overview

Here, we provide a summary of the progress made so far regarding unfixed nuclei isolation from post-mortem human brain samples and fluorescence-activated nuclei sorting (FANS) protocols in our lab. We have evaluated and further optimised protocols from the Nott and Paul Matthews Labs to better suit our experimental needs. Our research focuses on both the epigenome and transcriptome, which influences our choice of protocols to ensure compatibility with both types of analyses. The following sections detail the differences between the initial and current protocols, the reasons for the change,as well as the additional optimisations implemented so far.
### Initial protocol: Alexi Nott Lab

#### Key characteristics
- **Sample type:** Originally designed for frozen resected human tissue. Used for post-mortem tissue in our lab
- **Sample preparation:** Manual cutting of tissue in the hood, which can lead to inconsistencies and increased tissue loss
- **Volumes and equipment:** Utilises 15 mL Falcon tubes and a 7 mL douncer, increasing the risk of nuclei loss and requiring more reagents. The protocol uses a large centrifuge with a swinging bucket to ensure nuclei concentrate at the bottom of the tubes
- **Density gradient:** No sucrose density gradient used, which may be less effective for post-mortem tissues that are generally less clean, leading to increased debris and background autofluorescence
- **Antibodies:** NeuN-488 (MAB377X) and Olig2-647 (AB225100) pre-conjugated antibodies with overnight incubation at 4°C, leading to RNA degradation

**Reference:** [Reference paper for Nott Lab Protocol](https://www.biorxiv.org/content/10.1101/2020.10.23.351809v1)  
**Full protocol:** [Alexi Nott Lab protocol.docx](https://github.com/user-attachments/files/16431208/Alexi.Nott.Lab.protocol.docx)


#### When to use this protocol:
  - Suitable for cleaner, resected tissue samples.


#### When not to use this protocol:
  - Post-mortem tissues, which often require density gradients to manage debris and improve purity
  - Experiments needing preservation of RNA integrity for downstream assays due to the extended incubation times
  - Situations where precise tissue amounts are critical for downstream experimental analysis

### Current protocol: Paul Matthews Lab

#### Key characteristics
- **Sample type:** Frozen post-mortem human tissue
- **Sample preparation:** Uses a cryostat to cut samples into 80 µm sections, reducing stress and improving consistency
- **Volumes and equipment:** Employs smaller volumes and equipment, including a 2 mL douncer and 1.5 mL low-bind Eppendorf tubes, reducing reagent use and nuclei loss. The small centrifuge used has a fixed angle, causing nuclei to stick to the tube walls; this is somewhat mitigated by coating the tubes with BSA prior to the start of the experiment
- **Density gradient:** Includes a sucrose density gradient to manage post-mortem tissues effectively, helping to reduce autofluorescence
- **Antibodies:** NeuN (MAB377) and Sox10 (AF2864) antibodies (unconjugated) with a 1-hour incubation. Secondary antibodies (488 anti-goat and 647 anti-mouse) have a 30-minute incubation time, reducing total antibody incubation to 1 hour and 30 minutes. This approach helps preserve RNA integrity for downstream assays
- **scRNA-seq Compatibility:** Optimised for scRNA-seq and used to prepare nuclei for the 10X multiome sequencing (ATAC + gene expression) assay

**Reference:** [Reference paper for Matthews Lab Protocol](https://www.nature.com/articles/nprot.2016.015)  
**Full Protocol:** [Paul Matthews Lab protocol.docx](https://github.com/user-attachments/files/16431257/Paul.Matthews.Lab.protocol.docx)


#### When to use this protocol:
  - Ideal for post-mortem tissues, as it includes a density gradient that helps manage debris and reduces autofluorescence
  - Uses cryostat-cut samples, which reduces stress and allows consistency
  - Optimised for scRNA-seq, preserving RNA integrity

#### When not to use this protocol:
  - Samples requiring very large volumes where a larger centrifuge might be preferred

### Further optimisations implemented on the current protocol

- **Low-retention tips:** Utilised low-retention tips to reduce nuclei loss, minimising nuclei sticking to pipette tips
- **Centrifuge adaptation:** Combined the use of a large centrifuge with a swinging bucket for better nuclei pelleting (from the Nott protocol) with smaller volumes (1.5 mL low-bind Eppendorf tubes) to reduce reagent use (from the Matthews protocol), integrating the advantages of both approaches
- **Filtering steps:** Reduced FACS cap filtering steps from three to one before sorting to improve efficiency and reduce sample loss. Changed the 70 µm strainer midway through the density gradient filtering step to prevent blockage and sample loss
- **Ultracentrifugation step:** Reduced duration from 40 to 30 minutes.

### Optimisation of the staining strategy

To further optimise the protocol, we tested various staining strategies:

1. **Initial strategy:** Used the staining strategy suggested by the Paul Matthews Lab, with unconjugated NeuN and Sox10 antibodies. After obtaining clear populations, we tested additional optimisations described above to enhance nuclei yield
2. **Alternative antibodies:** Tested NeuN-488, Sox10-NL577, and IRF8-APC according to [Jon Mill's](https://www.protocols.io/view/fluorescence-activated-nuclei-sorting-fans-on-huma-36wgq4965vk5/v1). However, our FACS machine (BRC Aria II) lacks the necessary laser to detect NL577
3. **Microglia Sorting:**
   - Tested two rabbit Ikaros antibodies (product codes: A303-516A and PA5-95958), stained with AF647. Both antibodies showed significant non-specific binding, potentially due to high concentrations
   - Tested NeuN-488, Olig2-647, and IRF8-PE (clone: E6J8Q) with a reduced incubation time of 1 hour. This combination did not yield an IRF8+ population. All antibodies are pre-conjugated
   - Tested NeuN-488, Olig2-647, and IRF8-PE (clone: V3GYWCH) with the standard incubation time of 1 hour 30 minutes. This combination successfully identified an IRF8+ population with good counts. All antibodies are pre-conjugated. See the table below:

<img width="503" alt="IRF8" src="https://github.com/user-attachments/assets/c194dcc9-b702-4b7a-938f-b84a9a18f30b">


**Full tested antibody table:** [Antibodies-nuclei staining.xlsx](https://github.com/user-attachments/files/16431322/Antibodies-nuclei.staining.xlsx)


### Gating Strategy

Current gating strategy as per [Jon Mill's protocol](https://www.protocols.io/view/fluorescence-activated-nuclei-sorting-fans-on-huma-36wgq4965vk5/v1).

### Proteomics

To adapt the protocol for proteomics purposes we performed two experiments:
- **Experiment 1:** Lowered final BSA concentration from 1% to 0.1% before staining, then removed BSA and topped up with PBS. Observed nuclear clumping and low nuclei yield
- **Experiment 2:** Added 250 mM sucrose to the buffer before and after staining, in addition to lowering and removing BSA as described in Experiment 1. No clumping was observed, but nuclei counts were even lower. See the table below:

<img width="716" alt="BSA1   BSA2" src="https://github.com/user-attachments/assets/572343f5-42f0-4790-9850-cc817bdc6eec">

### Reducing autofluorescence

To address autofluorescence issues, we tested the use of True Black dye:
- We split the sample (100 mg each) into standard and True Black conditions (1:20 dilution in 70% ethanol). Reduced antibody incubation to 1 hour
- **Results:** Identified four populations: NeuN+, Olig2+, IRF8+, and triple negative. True Black seems to reduce background signal but also decreased overall staining intensity. The NeuN+ population decreased, and the IRF8+ population was less well-separated compared to previous experiments.


