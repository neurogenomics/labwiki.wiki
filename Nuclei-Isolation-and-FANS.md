# Overview

Here, we provide a summary of the progress made so far regarding unfixed nuclei isolation from post-mortem human brain samples and fluorescence-activated nuclei sorting (FANS) protocols in our lab. We have evaluated and further optimised protocols from the Nott and Paul Matthews Labs to better suit our experimental needs. Our research focuses on both the epigenome and transcriptome, which influences our choice of protocols to ensure compatibility with both types of analyses. The following sections detail the differences between the initial and current protocols, the reasons for the change, additional optimisations implemented so far, and future steps.

### Initial Protocol: Alexi Nott Lab

#### Key Characteristics
- **Sample Type:** Originally designed for frozen resected human tissue. Adapted for post-mortem tissue in our lab.
- **Sample Preparation:** Manual cutting of tissue in the hood, which can lead to inconsistencies and increased tissue loss.
- **Volumes and Equipment:** Utilises 15 mL Falcon tubes and a 7 mL douncer, increasing the risk of nuclei loss and requiring more reagents. The protocol uses a large centrifuge with a swinging bucket to ensure nuclei concentrate at the bottom of the tubes.
- **Density Gradient:** No density gradient used, which may be less effective for post-mortem tissues that are generally less clean, leading to increased debris and background autofluorescence.
- **Antibodies:** NeuN-488 (MAB377X) and Olig2-647 (AB225100) pre-conjugated antibodies with overnight incubation at 4°C, potentially leading to RNA degradation.

**Reference:** [Nott Lab Protocol](https://www.biorxiv.org/content/10.1101/2020.10.23.351809v1)  
**Full Protocol:** [Alexi Nott Lab Protocol.docx](#)

#### When to Use This Protocol
- **Pros:**
  - Suitable for cleaner, resected tissue samples.
  - Utilises a large centrifuge, which can be beneficial for concentrating nuclei at the bottom of the tubes.
- **Cons:**
  - Less effective for post-mortem tissues due to the lack of a density gradient, leading to increased debris and autofluorescence.
  - Manual tissue cutting can cause inconsistencies and increased tissue loss.
  - Extended antibody incubation time may degrade RNA, impacting downstream analyses.

#### When Not to Use This Protocol
- **Not Ideal For:**
  - Post-mortem tissues, which often require density gradients to manage debris and improve purity.
  - Experiments needing preservation of RNA integrity for downstream assays due to the extended incubation times.
  - Situations where precise tissue cutting is critical to minimise waste and ensure consistency.

### Current Protocol: Paul Matthews Lab

#### Key Characteristics
- **Sample Type:** Frozen post-mortem human tissue.
- **Sample Preparation:** Uses a cryostat to cut samples into 80 µm sections, reducing stress and improving consistency.
- **Volumes and Equipment:** Employs smaller volumes and equipment, including a 2 mL douncer and 1.5 mL low-bind Eppendorf tubes, reducing reagent use and nuclei loss. The small centrifuge used has a fixed angle, causing nuclei to stick to the tube walls; this is somewhat mitigated by coating the tubes with BSA prior to the start of the experiment.
- **Density Gradient:** Includes a sucrose density gradient to manage post-mortem tissues effectively, helping to reduce autofluorescence.
- **Antibodies:** NeuN (MAB377) and Sox10 (AF2864) antibodies (unconjugated) with a 1-hour incubation. Secondary antibodies (488 anti-goat and 647 anti-mouse) have a 30-minute incubation time, reducing total antibody incubation to 1 hour and 30 minutes. This approach helps preserve RNA integrity for downstream assays.
- **scRNA-seq Compatibility:** Optimised for single-cell RNA sequencing and used to prepare nuclei for the 10X multiome sequencing (ATAC + gene expression) assay.
- **Challenges:** The small centrifuge's fixed angle causes nuclei to stick to one side of the tube, partially mitigated by coating all tubes with BSA.

**Reference:** [Matthews Lab Protocol](https://www.nature.com/articles/nprot.2016.015)  
**Full Protocol:** [Paul Matthews Lab Protocol.docx](#)

#### When to Use This Protocol
- **Pros:**
  - Ideal for post-mortem tissues, as it includes a density gradient that helps manage debris and reduces autofluorescence.
  - Uses cryostat-cut samples, which reduces stress and increases consistency.
  - Optimised for single-cell RNA sequencing, preserving RNA integrity.
- **Cons:**
  - The small centrifuge's fixed angle can cause nuclei to stick to the tube walls, though this can be mitigated by coating the tubes with BSA.
  - Requires careful handling to avoid loss of nuclei due to sticking.

#### When Not to Use This Protocol
- **Not Ideal For:**
  - Samples requiring very large volumes or high-throughput processing where a larger centrifuge might be preferred.
  - Situations where minimising background staining and autofluorescence is critical, although improvements have been made with the sucrose density gradient.

### Further Optimisations Implemented on the Current Protocol

- **Low-Retention Tips:** Utilised low-retention tips to reduce nuclei loss, minimising nuclei sticking to pipette tips.
- **Centrifuge Adaptation:** Combined the use of a large centrifuge with a swinging bucket for better nuclei pelleting (from the Nott protocol) with smaller volumes (1.5 mL low-bind Eppendorf tubes) to reduce reagent use (from the Matthews protocol), integrating the advantages of both approaches.
- **Filtering Steps:** Reduced FACS cap filtering steps from three to one before sorting to improve efficiency and reduce sample loss. Changed the 70 µm strainer midway through the density gradient filtering step to prevent blockage and sample loss.
- **Ultracentrifugation Step:** Reduced duration from 40 minutes to 30 minutes.

### Optimisation of the Staining Strategy

To further optimise the protocol, we tested various staining strategies:

1. **Initial Strategy:** Used the staining strategy suggested by the Paul Matthews Lab, with unconjugated NeuN and Sox10 antibodies. After obtaining clear populations, we tested additional optimisations to enhance nuclei yield.
2. **Alternative Antibodies:** Tested NeuN-488, Sox10-NL577, and IRF8-APC according to [this protocol](https://www.protocols.io/view/fluorescence-activated-nuclei-sorting-fans-on-huma-36wgq4965vk5/v1). However, our FACS machine (BRC Aria II) lacks the necessary laser to detect NL577.
3. **Microglia Sorting:**
   - Tested two rabbit Ikaros antibodies (A303-516A and PA5-95958), stained with AF647. Both antibodies showed significant non-specific binding, potentially due to high concentrations.
   - Tested NeuN-488, Olig2-647, and IRF8-PE (clone: E6J8Q) with a reduced incubation time of 1 hour. This combination did not yield a clear IRF8+ population. All antibodies are pre-conjugated.
   - Tested NeuN-488, Olig2-647, and IRF8-PE (clone: V3GYWCH) with the standard incubation time of 1 hour 30 minutes. This combination successfully identified an IRF8+ population with good counts. All antibodies are pre-conjugated.

**Full Tested Antibody Table:** [Attach table](#)

### Gating Strategy

Current gating strategy as per [this protocol](https://www.protocols.io/view/fluorescence-activated-nuclei-sorting-fans-on-huma-36wgq4965vk5/v1).

### Proteomics

To adapt the protocol for proteomics purposes:
- **Experiment 1:** Lowered final BSA concentration from 1% to 0.1% before staining, then removed BSA and topped up with PBS. Observed nuclear clumping and low nuclei yield.
- **Experiment 2:** Added 250 mM sucrose to the buffer before and after staining, in addition to lowering and removing BSA as described in Experiment 1. No clumping was observed, but nuclei counts were even lower.

**Full Results Table:** [Attach table](#)

### Reducing Autofluorescence

To address autofluorescence issues, we tested True Black dye:
- **Protocol Comparison:** Split samples (100 mg each) into standard and True Black conditions (1:20 dilution in 70% ethanol). Reduced antibody incubation to 1 hour.
- **Results:** Identified four populations: NeuN+, Olig2+, IRF8+, and triple negative. True Black effectively reduced background signal but also decreased overall staining intensity. The NeuN+ population decreased, and the IRF8+ population was less well-separated compared to previous experiments. True Black dye is effective at reducing background autofluorescence but may impact staining intensity and overall population counts.

**Full Results Table:** [Attach table](#)


