The `HyPhy` pipeline implements the commandline (CLI) version of the software to enable users to conduct selection analyses. Many of the algorithms have been implemented, which are described below (also visit the [HyPhy website](http://hyphy.org/) to get detailed explanations of the methods and their applications).

## Arguments

The pipeline has been written to be as simple as possible. Essentially you only need to provide the following `HyPhy-pipeline` specific arguments:

* `--pipeline hyphy`: Run the `HyPhy` pipeline
* `--method <methods>`: A comma separated string of methods to run (methods include: fel,slac,fubar,meme,absrel,busted,relax)
* `--tree <tree>`:  A comma separated string of tree files to use with each method
* `--<method>_optional`: For each of the above methods, you can provide custom arguments to the command line call of the method. Replace `<method>` in the example command with your method of choice.

## Pipeline flow

By specifying the `--pipeline hyphy` argument, the `HyPhy` sub-workflow will be executed. The arguments `--method` and `--tree` are required  arguments for the `HyPhy` sub-workflow. 

The pipeline essentially builds all combinations of `method` + `tree`, running each combination as a separate job. Therefore, the number of submitted jobs would be the product of `methods x trees`. E.g. Methods = aBSREL, MEME. Trees = tree1.nw, tree2.nw, tree3.nw.

* aBSREL(tree1.nw, tree2.nw, tree3.nw) = aBSREL.tree1, aBSREL.tree2, aBSREL.tree3
* MEME(tree1.nw, tree2.nw, tree3.nw) = MEME.tree1, MEME.tree2, MEME.tree3

The process for each selection-method uses `GNU-parallel` to feed in alignment files in parallel (where `N-tasks = task.cpus`). This is to  to prevent over-submitting to the HPC-cluster. These analyses can take long times to run, but for the most part users are unlikely to have so many genes OR so many genes WITH high numbers of samples per gene that this approach is likely to become a problem.

*NOTE: All descriptions below are taken from the `HyPhy` website*

## Are individual sites subject to pervasive (across the whole phylogeny) positive or purifying selection?

* **FEL**: (Fixed Effects Likelihood) is suitable for small-to-medium sized data sets.
* **SLAC**: (Single-Likelihood Ancestor Counting) is an approximate method with accuracy similar to FEL, but suitable for larger datasets. However, SLAC is not suitable for highly-diverged sequences.
* **FUBAR**: (Fast, Unconstrained Bayesian AppRoximation) is suitable for medium-to-large data sets and is expected to have more power than FEL for detecting pervasive selection at sites. FUBAR is the preferred approach for inferring pervasive selection.

## Are individual sites subject to episodic (at a subset of branches) positive or purifying selection?

* **MEME**: (Mixed Effects Model of Evolution) tests for episodic selection at individual sites. Note that MEME does not accept a priori branch specifications (this feature is being introduced with v2.3-dev and later). MEME is the preferred approach for detecting positive selection at individual sites.

`MEME` should only be used when you have a sufficiently large number of sequences within each alignment to test site specific selection. See my [GitHub issue](https://github.com/veg/hyphy/issues/1305) for more details.

## Are individual branches subject to episodic (at a subset of sites) positive or purifying selection?

* **aBSREL**: (adaptive Branch-Site Random Effects Likelihood) is an improved version of the common "branch-site" class of models. `aBSREL` allows either for *a priori* specification of branch(es) to test for selection, or can test each lineage for selection in an exploratory fashion. Note that the exploratory approach will sacrifice power. `aBSREL` is the preferred approach for detecting positive selection at individual branches.

## Has a gene experienced positive selection at any site on a particular branch or set of branches?

* **BUSTED**: (Branch-Site Unrestricted Statistical Test for Episodic Diversification) will test for gene-wide selection at pre-specified lineages. This method is particularly useful for relatively small datasets (fewer than 10 taxa) where other methods may not have sufficient power to detect selection. This method is not suitable for identifying specific sites subject to positive seleciton.

## Has gene-wide selection pressure been relaxed or intensified along a certain subset of branches?

* **RELAX**: Tests for a relaxation (e.g. where purifying selection has become less stringent) or an intensification (e.g. where purifying selection has become stronger) of selection pressures along a specified set of "test" branches. This method is not suitable for detecting positive selection.


