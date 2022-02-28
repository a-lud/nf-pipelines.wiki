This sub-workflow is designed around assembling PacBio HiFi sequence reads into high-quality chromosomal assemblies, providing a range of assembly metrics along the way. 

## Arguments

The current version of the `Assembly` pipeline requires *at most* four inputs:

- `--input`: The input directory containing the HiFi fastq file - expects **one** file.
- `--assembler`: Which assembly software to use - currently only *hifiasm* is implemented
- `--hic`: Provide the directory path containing Hi-C reads that should be used in the assembly process
- `--busco_db`: The BUSCO database you wish to use. If your cluster has internet access it can be just the name (`tetrapoda`). Otherwise, provide a directory path to a pre-downloaded database (`/path/to/tetrapoda_odb10`).

## Pipeline overview

Below is an example of how the pipeline progresses (based on the Hi-C version)

![HiFi/Hi-C Assembly pipeline](https://github.com/a-lud/nf-pipelines/blob/master/misc/figures/assembly-flow.png)


