# What is LS<sup>X</sup>?

LS<sup>X</sup> is a script in R that runs the LS³ and LS⁴ algorithms of data subsampling for multigene phylogenetic inference. Both of these algorithms do a gene-by-gene inspection of the heterogeneity of evolutionary rates among user-defined lineages of interest (LOI). Then, using criteria that differ in both algorithms (more details [below](https://github.com/carlosj-rr/LSx/wiki/Introduction#is-lsx-for-me) and in the [papers](https://github.com/carlosj-rr/LSx/wiki/Citations)), they try to find a subsample of sequences that evolve at a homogeneous rate across all LOIs. If this subset is found, an alignment of the gene is produced with only the sequences that evolve homogeneously. At the same time, a table is also produced showing which sequences were “flagged” (the sequences that were removed), and which sequences were kept. If a subset of sequences that evolve at a homogeneous rate is _**not**_ found, the gene is flagged entirely.

Originally, a set of bash scripts were published to run LS³ on Linux computers (RiveraRivera and Montoya-Burgos 2016), but they were not very accessible nor user-friendly, and lacked some important options. Also, in those scripts, it was not possible to run LS⁴, as this algorithm was developed later. We hope to have changed this by completely reprogramming everything in R, including LS⁴.

LS<sup>X</sup> relies on PAML (Yang 2007) for optimizing the likelihood values, so it’s very useful to know at least a little about PAML in order to understand the power and the limitations associated to its maximum likelihood calculations.

# Is LS<sup>X</sup> for me?

Both algorithms included in LS<sup>X</sup> are for cases in which you are certain of the monophyly of 3 or more lineages, but you suspect that the relationships among them may be affected by artifacts due to lineage evolutionary rate heterogeneity, including long branch attraction (LBA). Your LOIs should comprise all of the ingroup species in the dataset. If you have some stray ingroup taxon/taxa that do/does not fall within any of your LOIs and whose position among your LOIs is not consequential, you can exclude it from the LS<sup>X</sup> analyses. If it is consequential, then, include it as a LOI on its own.

That said, while the amount of LOIs allowed is unlimited in the code, we recommend not to evaluate 5 or more LOIs at a time. As explained below, the input tree for the LS<sup>X</sup> analyses must have a polytomy at the base all of your LOIs, in order not to impose a particular branching arrangement when calculating the likelihood of the different models. Thus, the more LOIs declared, the larger the polytomy will be, and we have observed that this can result in strange allocations of substitution information.

If you have 5 or more monophyletic lineages whose interrelationships may be affected by lineage rate heterogeneity, you can still run LS<sup>X</sup>! Simply, analyze subtrees as 3- or 4-LOI cases, and then consolidate the information.

# Should I use LS³ or LS⁴?
Briefly, LS³ will only consider long branches to be disrupting lineage rate heterogeneity, whereas LS⁴ will also consider short branches. We have noticed that LS³ can be more stringent, and can flag more genes than LS⁴. We use both.