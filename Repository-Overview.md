The structure of the repository is below

```text
nf-pipelines
├── main.nf
├── lib
├── nextflow.config
├── conf
├── bin
├── nf-modules
├── nf-workflows
└── nextflow_schema.json
```

## Main.nf

The `main.nf` script is what is used by `Nextflow`. 

```bash
nextflow run main.nf <arguments>
```
From this script, arguments are checked and sub-workflows are selected.

## Lib

This directory houses two scripts:

- **NfSchema.groovy**: This script is responsible for parsing the `schema` file and checking the input arguments
- **WorkflowMain.groovy**: This script contains an initialisation function (calls the `NfSchema.groovy` code) and accessory functions.

## Nextflow.config/Conf

The `nextflow.config` file handles 

## Bin

## NF-modules

## NF-workflows

## nextflow.config

##

* This repository: Contains all code involved in kicking off sub-workflows
* Workflows directory: A git-submodule of pipelines that can be run by the `nf-pipelines` directory
* Modules: The modules sub-directory is a git sub-module that contains a library of processes that are utilised by the sub-workflows

## Git submodule directories

The `workflows` and `modules` directories are git-submodules. They are self contained repositories that I maintain that are designed to be modular. If you wanted to adapt them, it shouldn't take much to get them working with your own pipeline.

## Nextflow

This pipeline is a `Nextflow` pipeline, meaning the `nextflow` binary needs to be installed. Visit the `Nextflow` website for how to install it.

## Software management

The software in this pipeline is managed by `conda`. This is to simplify installation and version lock software to prevent incompatibilities from forming. The pipeline will create a `nf-condaEnvs` into your `hpcfs` directory on Phoenix. I have made the assumption that most of these pipelines will be run in a cluster environment, so `conda` is not configured to run in `local` mode. 
