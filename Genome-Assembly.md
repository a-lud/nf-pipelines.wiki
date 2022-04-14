This sub-workflow is designed around assembling PacBio HiFi sequence reads into high-quality chromosomal assemblies.

## Arguments

The current version of the `Assembly` pipeline requires *at most* four inputs:

```
--input string               Directory path containing the HiFi Fastq file/s.
--assembly string            Which genome assembly output to analyses. Options: primary, haplotype1, haplotype2, haplotypes, all.
--hic string                 Directory path containing the Hi-C Fastq files.
--scaffolder string          Which scaffolding software to use Options: pin_hic, salsa2, all.
--busco_db string            Directory path to a pre-downloaded BUSCO database.
```

## Argument overview

Below I provide a little more information about each of the arguments above and why they've been chosen/implemented the way they have.

### Input

The main input to the pipeline is a directory path to the HiFi PacBio reads. These are the foundation to the assembly. This pipeline
expects **ONE** FASTQ file with all the reads. I could enable multiple different files, but I'd simply merge them before doing any
work with them.

### Assembly

Hifiasm produces a range of outputs to work with depending on the data that you give it. If you provide HiFi and Hi-C data, it will generate not only the `primary` assembly, but also separate assemblies for `haplotype-1` and `haplotype-2`. These files should contain phased scaffolds/chromosomes, however the *collection* of sequences will be a mix of maternal/paternal sequences e.g. chromosome one is maternal in origin, but chromosome two is paternal in origin. To properly phase the collections of sequences into maternal and paternal files you would require Trio data. 

Anyway, I provide the option to specify which sequence/s you wish to progress with - `primary`, `haplotypes` (both haplotypes), `haplotype1`, `haplotype2` or `all`. Just note: **providing `all` will use a fair bit of disk space. Consider this if you have a quota**.

### Hic

Similar to the `--input` argument, the `--hic` argument just expects a directory path to where the Hi-C files are located.

### Scaffolder

There are many scaffolding tools out there, however `pin_hic` and `SALSA2` seem to be some of the best. The argument `--scaffolder` can take the arguments: `pin_hic`, `salsa2`, `all`. This simply lets you choose which tool to scaffold with, or to use both if you want to compare. From my testing, `pin_hic` seems to be as good as `SALSA2` and works considerably faster while using less disk space.

### BUSCO DB

To run BUSCO you need to specify a database to use. The Phoenix HPC at Adelaide University doesn't have internet access on the compute-nodes. Therefore, I've simply required that you download the database you want to use ahead of time and pass its location to this argument.

## Pipeline overview

Below is an example of how the pipeline progresses (based on the Hi-C version)

![HiFi/Hi-C Assembly pipeline](https://github.com/a-lud/nf-pipelines/blob/master/misc/figures/assembly-flow.png)


