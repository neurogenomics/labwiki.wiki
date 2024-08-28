The European Nucleotide Archive (ENA) is a comprehensive database of genomic sequence data. Details of the data submission process can be found in the [ENA documentation](https://ena-docs.readthedocs.io/en/latest/index.html). Here we provide a streamlined tutorial that should be easier to follow!

1. Navigate to the [ENA submission page](https://www.ebi.ac.uk/ena/browser/submit) and click "Submit to ENA using Webin Portal". Enter the login details for the lab's ENA account (they should be in the lab's Slack channel). Upon successful login you will see the below page.

<div align="center">
  <img src="https://github.com/user-attachments/assets/dedecfae-0513-49ee-9ad3-aafd05735d8e" alt="image" width="1000">
</div>

<br>

2. Register a study.

> Click on "Register Study" and fill out the form. Much of this information can be amended at a later date. This is convenient if you do not know when you want your data to be made publicly available; you can just set a date two years in the future and then amend the release date when necessary. Note that on the release date, your study and any associated data will be made public. Once public, your study cannot be made private again. 

<div align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/836fbf52-3bc3-42b1-a9cd-7e841b47d581">
</div>

<br>

3. Register a sample.

> The sample corresponds to the sequenced biomaterial. Click on "Register Sample" and download the checklist that most closely relates to the type of sample you are uploading. This will probably be the "default sample". The checklist will have mandatory fields that must be completed, such as the taxonomy ID of the organism from which the sample comes.

<div align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/caa9c845-e2ed-49b8-a4e5-3e37c31db7b1">
</div>

<br> 

> If you want to include additional information, toggle the optional fields (like cell type or tissue type). When you have selected the options you want, download the spreadsheet. Open the spreadsheet in Excel and fill it out according to the instructions under [Step 2](https://ena-docs.readthedocs.io/en/latest/submit/samples/interactive.html) of the ENA documentation.

4. Use a command-line FTP client to transfer your read data to the ENA.

> First, you need to open up the terminal and navigate to the folder where your read data is stored (if the data is on the HPC, log in). When you have found the read data, type `lftp webin2.ebi.ac.uk -u ENA_USERNAME`, replacing ENA_USERNAME with the lab account username. Click enter, and you will be prompted to enter the account password. If you don't have lftp, you can install lftp using [Brew](https://formulae.brew.sh/formula/lftp) (Mac) or [Conda](https://anaconda.org/conda-forge/lftp) (Windows and Mac).

> With the connection established, transfer your read data using the command `mput ./FILE_NAME`. File transfers can take a while, and when they have finished, you can use the `ls` command to confirm the transfer was successful.

5. Submit a run.








