## Learning NextFlow

A complete 10 hour workshop on learning NextFlow has been digitised by Seqera Labs: [the videos](https://www.youtube.com/playlist?list=PLPZ8WHdZGxmUv4W8ZRlmstkZwhb_fencI) and [the online resources](https://seqera.io/training/).

The lab's full set of tutorial's for NextFlow are available [here](https://github.com/neurogenomics/NextFlowIntro) but these remain a work in progress. We had a workshop in Feb 2020 and we kept the discussion and logs of this in a slack channel #nextflow-workshop... take a look on there for example scripts and relevant links. 

This example scripts shows how to launch an Rscript from Nextflow in parallel on the cluster:

```
#!/usr/bin/env nextflow
params.datasets = ['iris', 'mtcars']
process writeDataset {
    executor = 'pbspro'
    clusterOptions = '-lselect=1:ncpus=1:mem=1Gb -l walltime=24:00:00 -V'
    tag "${dataset}"
    publishDir "$baseDir/data/", mode: 'copy', overwrite: false, pattern: "*.tsv"
    input:
    each dataset from params.datasets
    output:
    file '*.tsv' into datasets_ch
    """
    module load R
    """
    """
    #!/usr/bin/env Rscript 
    data("${dataset}")
    write.table(${dataset}, file = "${dataset}.tsv", sep = "\t", col.names = TRUE, row.names = FALSE)
    """
}
```

Some tutorial information for Nextflow from a workshop at the Sanger is available [here](https://github.com/BovReg/nf-faang-workshop20).

An active NextFlow chatroom where you can ask questions is [on gitter](https://gitter.im/nextflow-io/nextflow).

# Setting up the config file for Imperial HPC

Use this config file to set up NextFlow on Imperial HPC:
https://combiz.github.io/scflow-manual/infrastructure-configuration-1.html

The best way to do this is to pass -profile imperial or -profile imperial_mb (for users with MEDBIO access) to  nextflow run. 

Alternatively, the config file can be passed as an argument, e.g.

```
nextflow run nf-core/atacseq --input raw_data/HK5M2BBXY/design.csv --genome GRCh37 -c /path/to/your/custom.config -r 1.2.1
```

Alternatively, put the config file in $HOME/.nextflow, as a filed named config

Note that if you do not yet have access to medbio, then you should comment out the lines about the medbio queues:

```
process {
 // NOTE: queue lines are commented out bc you first need to request access to these special queues from RCS.
 beforeScript = 'module load singularity'
 executor = 'pbspro'
 // queue = 'pqmedbio-tput'
 //queue = 'med-bio' !! this is an alias and shouldn't be used
 //withLabel:process_large {
 // queue = 'pqmedbio-large'
 // }
}
```

See the note about [computing](https://osf.io/6w7f9/wiki/Computing/) for info about requesting access to medbio

## Order of NextFlow configs matters!

Profile order (using -profile) matters: if multiple profiles are specified (e.g. -`profile singularity,Imperial`) nf-core will give precedence to the first profile over the second (if they have an overlapping parameters). So in this example, singularity would overwrite any overlapping Imperial parameters.

If you specify both `-c <custom_config>` and `-profile <institutional_profile>`, `-c` will always overwrite `-profile` (regardless of the order in which you specify -c and -profile arguments).

There is a 15 minutes video about configs here: https://www.youtube.com/watch?v=cXBYusdjrc0&feature=youtu.be

# NextFlow on the Cloud
## NextFlow on Google Cloud Life Sciences Platform (GCP)

Follow the guide here: https://cloud.google.com/life-sciences/docs/tutorials/nextflow

## NextFlow on Amazon Web Services (AWS)

This repo explains how to do it: 
[independentdatalab/tf-aws-env-nf: Terraform template to create AWS resources to execute jobs using nextflow](https://github.com/independentdatalab/tf-aws-env-nf)

# NF-Core
## Downloading the singularity image in advance

NF-Core pipelines often don't work if you haven't downloaded the singularity image in advance. They will hang at the stage where the image is downloaded. You will get an error that looks like:

```
2020/12/14 18:19:52 info unpack layer: sha256:3d98cc5df0f94e423e4855ac17be437fe31d30a5827a
INFO:  Creating SIF file...
```

Generally, it is better to download the singularity image outside of the pipeline and save in the same dir as the cacheDir path for the singularity option in the custom config file.
