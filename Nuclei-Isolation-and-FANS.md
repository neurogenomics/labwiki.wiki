# Overview

Here, we provide a summary of the progress made so far regarding unfixed nuclei isolation from post-mortem human brain samples and fluorescence-activated nuclei sorting (FANS) protocols in our lab. We have evaluated and further optimised protocols from the Nott and Paul Matthews Labs to better suit our experimental needs. Our research focuses on both the epigenome and transcriptome, which influences our choice of protocols to ensure compatibility with both types of analyses. The following sections detail the differences between the initial and current protocols, the reasons for the change, additional optimisations implemented so far, and future steps.

# Initial Protocol: from Alexi Nott Lab

## Key characteristics

* Sample type: frozen resected human tissue
* Sample preparation: Manually cut tissue in the hood, which is less precise and leads to inconsistencies in the amount of tissue used
* Volumes and equipment: Almost all the steps are performed in 15mL falcons. The use of larger volumes and equipment (such as a 7mL douncer and larger centrifuge) increases the risk of nuclei loss, and require more reagents 
* Density gradient: No density gradient is used; the protocol was optimised for cleaner, resected tissues. Post-mortem tissues are generally not as clean and a density gradient is usually recommended, however this can also lead to a greater sample loss
* Antibodies: **NeuN 488** (product code: MAB377X) and **Olig2 647** (product code: AB225100) pre-conjugated antibodies are used, with **overnight** incubation. The overnight incubation at 4C can cause RNA degradation.


Reference:  https://www.biorxiv.org/content/10.1101/2020.10.23.351809v1 

Full protocol: [Alexi Nott Lab protocol.docx](https://github.com/user-attachments/files/15836476/Alexi.Nott.Lab.protocol.docx)



# Current Protocol: from Paul Matthews Lab

## Key characteristics

* Sample type: frozen post-mortem human tissue
* Sample preparation: A cryostat is used to cut samples into 80 µm sections. These smaller sections facilitate easier homogenisation, produce less stress on the sample compared to manual cutting, and ensure consistency in the amount of tissue used
* Volumes and equipment: The protocol uses smaller volumes, a 2 mL douncer, and a small centrifuge, resulting in the use of fewer reagents. All steps are performed in 1.5 mL low-bind Eppendorf tubes to minimise nuclei loss due to sticking
* Density gradient: Includes a density gradient to handle post-mortem tissues
* Antibodies: **NeuN** (product code: MAB377)and **Sox10** (product code: AF2864) antibodies (not previously conjugated) are used with an incubation time of 1 hour. Secondary antibodies (**488 anti-goat** and **647 anti-mouse**) have an incubation time of 30 minutes, reducing the total antibody incubation time to **1 hour and 30 minutes**
* scRNA-seq compatibility: The protocol is optimised for scRNA-seq and is specifically used to prepare nuclei for the 10X multiome sequencing (ATAC + gene expression) assay
* Challenges: The small centrifuge used has a fixed angle, causing nuclei to stick to one side of the tube. This sticking was tried to be reduced by coating all the tubes with BSA


Reference: https://www.nature.com/articles/nprot.2016.015 

Full protocol: [Paul Matthews Lab protocol.docx](https://github.com/user-attachments/files/15836404/Paul.Matthews.Lab.protocol.docx)


# Further optimisations implemented on the current protocol

* Low-retention tips: Using low-retention tips to reduce the loss of nuclei
* Centrifuge adaptation: We use a large centrifuge with a swinging bucket and low-bind Eppendorf tubes, employing FACS tubes as adapters. This reduces nuclei loss by ensuring that nuclei concentrate at the bottom of the tubes rather than sticking to the walls
* Filtering steps: Reduced filtering steps from three to one before sorting to improve efficiency and reduce sample loss

## Gating strategy

current gating strategy as per https://www.protocols.io/view/fluorescence-activated-nuclei-sorting-fans-on-huma-36wgq4965vk5/v1 

# Next Steps

We plan to integrate the following pre-conjugated antibodies into the current protocol this would allow us to also sort for microglia and will reduce the washing steps between primary and secondary antibody incubation: 
* **NeuN 488** (product code: MAB377X): neurons
* **Sox10 NL557** (product code: NL2864R): oligodendrocyte 
* **IRF8 APC** (product code: 17-9852-82): microglia
