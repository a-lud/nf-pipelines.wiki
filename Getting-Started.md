This page provides an introduction to running this pipeline. I'll try and detail some of key steps and gotchya's that you'll likely
encounter when getting started.

<!--ts-->
- [Installation](https://github.com/a-lud/nf-pipelines)
- [Data preparation](#data-preparation)
  - [Sanitize file names](#sanitize-file-names)
  - [Aggregate and compress](#aggregate-and-compress)
- [Setting up your workspace](#setting-up-your-workspace)
<!--te-->

## Installation

The instructions for how to install the pipeline are in the `README`.

## Data preparation

Before running any analyses, it's usually important to curate your data files a little to ensure a smooth experience.

### Sanitize file names

Remove unusual characters from file names before running any data. The last thing you want is a typo, non-standard character or incorrect
name being carried through an analysis pipeline. I usually also like to set specific characters as separators (e.g. '-' or '_'). For example,
I'll use hyphens as field separators and underscores as a replacement for white space. Further, it's typically a good idea to have a **consistent** file naming scheme.

### Aggregate and compress

If you have multiple sequence runs for a single sample, combine the files (unless there is a purpose to keeping them separate). Further,
compress large files to save disk space.

## Setting up your workspace

I've written these pipelines to be compatible with the *Phoenix HPC* at Adelaide University. Phoenix users have a `$FAST` partition
that is ~1TB in size and has fast I/O. **I recommend that the pipeline and data files you intend to use be installed in a location**
**similar to this on your own system!** 

The `README` specifies that a working versions of `Nextflow` and `conda` are needed to run these pipelines. It does not matter how these
are installed (e.g. locally, through a package manager or via modules (EasyBuil)), they just need to be present in your `PATH`.

The pipeline installs software via `conda`, essentially creating self-contained `conda environments` for each process. Rather than
creating the conda environments every time the pipeline is run, they are stored in a cache directory within the `nf-pipelines` repository.
As such, it is important that you clone the pipeline repository to a location that has sufficient storage to handle multiple conda
environments of varying size (hence the recommendation above to install somewhere with plenty of space).

## Running the pipeline

To run the pipeline on your own data, generate a *bash* script with a call to the pipeline (see below).

```bash
#!/usr/bin/env bash

# Helps to not overwhelm the head node
export NXF_OPTS="-Xms500M -Xmx2G"

# Can ignore this if you have nextflow available from $PATH
CONDA_BASE=$(conda info --base)
source "${CONDA_BASE}/etc/profile.d/conda.sh"
conda activate nextflow-env

## Pipeline/Directory paths
PIPE="/home/a1234567/hpcfs/software/nf-pipelines"       # Path to where you cloned this repo on your system
OUTDIR="/path/to/assembly-test"                         # Parent directory to pipeline output (see call below)

mkdir -p ${DIR}                                         # Make parent directory

# Call to the Nextflow pipeline
nextflow run ${PIPE}/main.nf \
    -profile 'conda,slurm' \                            # Conda for software/slurm for hpc execution
    -work-dir "${OUTDIR}/test-work" \                   # Manually specifying working directory location
    -with-notification 'first.last@email' \             # Your email. Will send a nicely formatted run-summary
    --outdir "${OUTDIR}" \                              # Output directory location. Sub-directories will be made in here
    --pipeline 'assembly' \                             # Which sub-workflow to run (only assembly is supported currently!)
    --input '/path/to/hifi/data/dir' \                  # Path to directory containing HIFI FASTQ file
    --hic '/path/to/hic/data/dir' \                     # Path to directory containing Hi-C FASTQ file
    --scaffolder 'salsa2'                               # Which scaffolding tool to use
    --assembly 'primary' \                              # Which Hifiasm output to use throughout the pipeline
    --busco_db '/path/to/busco_db/tetrapoda_odb10' \    # Path to pre-downloaded BUSCO database
    --partition 'skylakehm' \                           # Which HPC partition to submit the job to
    -resume                                             # I leave this in. Resume the pipeline if it fails for some reason

conda deactivate
```

I'll typically run this script from a screen environment on the head node.

```bash
$ screen -S nf-assembly         # This will activate a screen environment
$ bash nf-assembly.sh           # Run the bash script (e.g. example above)
```

You should then be greeted by something that looks like the following

```text
N E X T F L O W  ~  version 21.10.0
Launching `/home/a1645424/hpcfs/software/nf-pipelines/main.nf` [kickass_poincare] - revision: efba8a88d7
---------------------------- mandatory -----------------------------------------

outdir                       /path/to/assembly-test
pipeline                     assembly
partition                    skylakehm

---------------------------- nf_arguments --------------------------------------

start                        2022-04-14T10:30:53.253378+09:30
workDir                      /path/to/assembly-test/test-work
profile                      conda,slurm

---------------------------- assembly ------------------------------------------

input
 - path                      /path/to/hifi/data/dir
 - pattern                   *.fastq.gz
 - nfiles                    1
assembly                     primary
hic
 - path                      /path/to/hic/data/dir
 - pattern                   *_R{1,2}.fastq.gz
 - nfiles                    2
scaffolder                   salsa2
busco_db                     /path/to/busco_db/tetrapoda_odb10

---------------------------- cluster -------------------------------------------

partition                    skylakehm
max_memory                   377 GB
max_cpus                     40
max_time                     3d

[67/2844aa] process > ASSEMBLY:hifiadapterfilt (HifiAdapterFilt hydmaj) [  0%] 0 of 1
[-        ] process > ASSEMBLY:seqkit_fq2fa                             -
[-        ] process > ASSEMBLY:hifiasm_hic                              -
[-        ] process > ASSEMBLY:busco_contig                             -
[-        ] process > ASSEMBLY:bwa_mem2_index                           -
[-        ] process > ASSEMBLY:arima_map_filter_combine                 -
[-        ] process > ASSEMBLY:arima_dedup_sort                         -
[-        ] process > ASSEMBLY:matlock_bam2                             -
[-        ] process > ASSEMBLY:pin_hic                                  -
[-        ] process > ASSEMBLY:salsa2                                   -
[-        ] process > ASSEMBLY:busco_salsa2                             -
[-        ] process > ASSEMBLY:busco_pin_hic                            -
[-        ] process > ASSEMBLY:assembly_visualiser_pin_hic              -
[-        ] process > ASSEMBLY:assembly_visualiser_salsa                -
[0a/46267b] process > ASSEMBLY:kmc (KMC hydmaj)                         [  0%] 0 of 1
[-        ] process > ASSEMBLY:genomescope                              -
```

Once it looks like everything is running ok, you can exit the screen environment by pressing `ctrl + a + d`. \
To get back to your screen environment, type `$ screen -r nf-assembly`