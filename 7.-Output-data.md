# Gene-level outputs
LS<sup>X</sup> will produce several files and folders. For a given gene “gene1”, it will produce:  
* A folder, `gene1_LS3/` or `gene1_LS4/` (depending on which variation of the algorithm was used), in which you will find the alignments for all data subsamples taken for that gene (each subsample is prepended with “ss”, so, for example, the alignment of subsample 22 will be `gene1_ss22.phy`). Also, for each subsample, you will find the backbone tree used for branch length optimization (e.g. `gene1_ss22_backbone.nwk`), the same tree with optimized branch lengths (e.g.
`gene1_ss22_branchopt.nwk`), the tree with branch lengths optimized assuming a model of homogeneous lineage rates (e.g. `gene1_ss22_SR.nwk`), and the tree with branch lengths optimized assuming heterogeneous lineage rates (e.g. `gene1_ss22_MR.nwk`). Also, all of the PAML output files for these analyses will be there.
* An alignment called `gene1_homRatesLS3.phy` or `gene1_homRatesLS4.phy` (again, depending on the type of analysis) that includes only the sequences that were found to evolve at a homogeneous rate. If no such sequence subset can be found for that gene, this file will not be present.
* A table called `gene1_LS3Out.csv` or `gene1_LS4Out.csv`, depending on the type of analysis, in comma-separated format (.csv, this format can be read in OpenOffice, LibreOffice, Excel, R, …). This table has a summary of all the information of the sequence subsampling process for that gene and all subsampling steps, including the rates and relative rate of all lineages, the p-value of the LRT, and the sequences removed.  

# Dataset-level outputs
In addition, LS<sup>X</sup> will produce a presence/absence table that shows, for the entire set of genes analyzed, the taxa/OTUs that were present/absent in their homogeneous-rates sequence subsample. Taxa that are present are plotted as `1`, taxa that are absent because they were flagged are plotted as `0`, taxa that were not present in the original alignment are shown as `NA`, and if a gene was flagged in its entirety, all of its taxa are plotted as `0`.

_Example (table fragment):_  

|  | Species1 | Species2 | Species3 | Species4 | Species5 | Species6 |
| --- | --- | --- | --- | --- | --- | --- |
| gene1.phy | 1 | 0 | 0 | 1 | 0 | 1 |
| gene2.phy | 1 | 1 | 0 | 1 | 1 | 1 |
| gene3.phy | 1 | 1 | 1 | 1 | 1 | 1 |
| gene4.phy | 0 | 1 | 1 | 0 | 1 | 1 |
| gene5.phy | 0 | 0 | 0 | 0 | 0 | 0 |
| gene6.phy | 0 | 0 | 0 | 0 | 0 | 0 |
| gene7.phy | 0 | 0 | 0 | 0 | 0 | 0 |
| gene8.phy | 1 | 1 | 1 | 1 | 0 | 1 |
| gene9.phy | 1 | NA | 0 | 0 | NA | 1 |
| gene10.phy | 0 | 1 | NA | 1 | 0 | 1 |

The filename of this table starts with `LS3_presAbsTot` or `LS4_presAbsTot` (depending on the type of analysis), followed by a time stamp of when it was produced.