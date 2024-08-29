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

> If you want to include additional information, toggle the optional fields (like cell type or tissue type). When you have selected the options you want, download the spreadsheet. Open the spreadsheet in Excel and fill it out according to the instructions under [Step 2 & 3](https://ena-docs.readthedocs.io/en/latest/submit/samples/interactive.html) of the ENA documentation.

4. Use a command-line FTP client to transfer your read data to the ENA.

> First, you need to open up the terminal and navigate to the folder where your read data is stored (if the data is on the HPC, log in). When you have found the read data, we need to generate an MD5 hash for each file that we plan on uploading. This can be done with a single command:

<div align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/aa5e2456-062d-427a-8963-d30a74bda18e">
</div>

<br> 

> Make a note of each file's hash, as you will need this for a later step! With the hashes generated, we can now upload the data to the ENA. Type `lftp webin2.ebi.ac.uk -u ENA_USERNAME`, replacing ENA_USERNAME with the lab account username. Click enter, and you will be prompted to enter the account password. If you don't have lftp, you can install lftp using [Brew](https://formulae.brew.sh/formula/lftp) (Mac) or [Conda](https://anaconda.org/conda-forge/lftp) (Windows and Mac).

> With the connection established, transfer your read data using the command `mput ./FILE_NAME`. File transfers can take a while, and when they have finished, you can use the `ls` command to confirm the transfer was successful.

5. Submit a run.

> This is the final stage and is similar to how we registered a sample. Start by clicking on "Submit Reads" and then select the file format of your read data (e.g. BAM or FASTQ). 

<div align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/e9f6e2b7-8c91-484f-bdf4-a3341e8b1884">
</div>

<br>

> Next, download the template and open it in Excel. For details of each field, refer to the "Please select fields" page (you will need to include details of the sequencing). 

<div align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/993f79e8-77b3-4243-a6c2-3237f24784c8">
</div>

<br>

> Again, follow any guidance on [this page](https://ena-docs.readthedocs.io/en/latest/submit/reads/interactive.html) of the ENA documentation.  With the spreadsheet completed and submitted, you have finished the upload process! Much of the information you have supplied through the previous steps can be edited by clicking on "Studies Report", "Sample Report" or "Runs Report", so do not worry if you have made any mistakes or typos. Also, remember to change the release date of the study if necessary. 








