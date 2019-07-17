# Sequence alignments
LS<sup>X</sup> reads sequence data in PHYLIP interleave format. Both LS³ and LS⁴ algorithms approach the sequence subsampling in a gene-by-gene manner, so independent alignment files are expected for each gene.

**Important notes on format:**

* All sequences must be aligned (i.e., all sequences must be of the same length).
* The taxa/OTU names must be unique within an alignment, and match across all gene alignment files.
* Avoid at all costs taxa/OTU names that are subsets of others. For example, `Celegans` and `Celegans1` will give trouble, but `Celegans1` and `Celegans2` won’t.
* We **highly** recommend that the species names are of 10 characters maximum. This avoids any problem of name changing due to truncation by some software.  

# Alignment file table with (optional) PAML models of sequence evolution
In order to tell LS<sup>X</sup> which gene alignments to analyze, you need to give it the list of filenames. This is a plain text file, and if more than one column is added (see Example 2 and 3 below), columns are separated by commas. In it, you list the file names, and also if you want to give some information to PAML on the model of sequence of evolution to be used.

## Example 1
An alignment input file for the analysis of nucleotide or amino acid data, for which you want to use the default sequence evolutionary model parameters. The default for nucleotides is GTR+G with 4 rate categories, and the default for amino acids is the rate matrix given by the `DefaultAAMatrix` value (user-defined, see below in LS<sup>X</sup> Input File details), also with the gamma model of site heterogeneity with 4 rate categories:

> gene1.phy  
gene2.phy  
gene3.phy  
gene4.phy  
gene5.phy  

## Example 2
An alignment input file input for the analysis of nucleotide data, for which you want to specify the sequence evolutionary model to PAML:

> gene1.phy,1,,,  
gene2.phy,5,G,8  
gene3.phy,7,G,10  
gene4.phy,7,G,10  
gene5.phy,7,G,10  

The first column contains the alignment’s file name, the second column has the code for the model of sequence evolution as used by PAML (see **Table 1** below), the third column contains a request of the gamma distribution model of site rate heterogeneity (leave blank if the gamma distribution is not needed), and the fourth column, how many gamma site rate categories you want (also leave blank if the gamma distribution is not needed). Notice that when the gamma model of site heterogeneity is not needed, the 3<sup>rd</sup> and 4<sup>th</sup> columns are left blank, but the commas must be there.

### Table 1
_Codes for models of nucleotide evolution used in PAML (more info in PAML's manual)_  

| Sequence Evolution Model | PAML's Code Number |
| --- | --- |
| JC69 (a.k.a. Jukes-Cantor) | 0 |
| K80 (a.k.a. Kimura-2-parameter, K2P) | 1 |
| F81 | 2 |
| F84 | 3 |
| HKY85 (a.k.a. HKY) | 4 |
| T92 | 5 |
| TN93 (a.k.a. Tamura-Nei 93) | 6 |
| REV (a.k.a. GTR) | 7 |
| UNREST | 8 |
| REVu | 9 |
| UNRESTu | 10 |

In Example 2, _gene1_ uses the **Jukes-Cantor** model without employing the gamma distribution to estimate site rate heterogeneity, _gene2_ uses the **T92** model with the gamma distribution, with 8 site rate categories, and the last three genes use the **GTR** model with the gamma distribution, and 10 rate categories.  

## Example 3
An alignment input file input for the analysis of amino acid data, for which you want to specify the sequence evolutionary model to PAML:  
> gene1.phy,wag.dat,G,8  
gene2.phy,jones.dat,G,4  
gene3.phy,mtmam.dat,,,  
gene4.phy,lg.dat,G,8  
gene5.phy,lg.dat,G,8  

PAML doesn’t have a code for the amino acid model, but instead has files with the matrices that are used. The name of the file of the matrix you want to apply goes in the second column (these matrices are included in the downloaded package of PAML). The third and fourth columns are, like before, whether you would like to use the gamma distribution to model site rate heterogeneity, and if so, how many categories you want to use. Hence, _gene1_ uses the **WAG** matrix with the gamma distribution, and 8 site rate categories, _gene2_ uses the **JTT** matrix, with the gamma distribution and 4 rate categories, _gene3_ uses the **mtMAM** matrix, without modeling site rate heterogeneity, and the last two use the **LG** matrix with the gamma distribution and 8 site rate categories.

# Guide tree for likelihood estimation
The guide tree is in Newick (parenthesis) format, in which the monophylies of the ingroup, the outgroup, and all of the LOIs are present, and it must be rooted. The other relationships need not be resolved. However, we recommend to add as much topological information as possible, especially the relationships among the outgroups. However, the essential point about this tree is that the relationship among your LOIs is a polytomy (see schematic example in **Figure 1**).

**The names of all taxa/OTUs have to be identical to the names they have in the alignments**, and this tree should contain all possible taxa/OTU that will be analyzed. In other words, all of the taxa/OTUs in the alignments have to be in the tree (although not all of the taxa/OTUs in the tree have to be in all of the alignments).

![](https://github.com/carlosj-rr/LSx/blob/master/other/manual_fig1.png)
### Figure 1
A schematic representation of the input tree needed for LS<sup>X</sup> analyses. In the left, a phylogeny where the placing of some lineages may be the result of lineage rate heterogeneity (nodes marked with a “?”). In the right, the input tree given to LS X to reduce lineage rate heterogeneity. Four LOIs are declared, and the relationship among them is a polytomy.

# Lineage-taxon file
This file is a table that states to which LOI each taxon/OTU belongs. It is in raw text, with columns delimited with commas (as is the gene input table). On the first field is the LOI to which a taxon/OTU belongs, and the second field is the name of that taxon as it appears in the alignments and input tree.  
_Example:_  
> Clade1,Species1  
Clade1,Species2  
Clade2,Species3  
Clade2,Species4  
Clade3,Species5  
Clade3,Species6  
Clade3,Species7  
Clade4,Species8  
Ogs,Species9  
Ogs,Species10  

While the formatting of the species name is not constrained (except for the points mentioned [above](#Sequence-alignments)), the name of the LOI must be as shown in the example, i.e. Clade1, Clade2, Clade3, Clade4, etc. Also, the outgroups must be identified as “Ogs”.

# LS<sup>X</sup> input file
This is the core file of instructions for LS<sup>X</sup>, and contains some variable declarations that will pass directly into R. It is important that each variable entry is in “double quotes”, as shown in the example below.

_Example:_  
> \# LS3/LS4 R input file  
\# Remember that all input is to the LEFT  
\# of the equal sign (=) and MUST be in  
\# "double quotes"  
\#  
listFile = "Gene_Input_List.txt"  
guideTree = "Input_Tree.nwk"  
CladeSpeciesFile = "Lineage_taxon_File.txt"  
GenericPamlCtrlFile = "aaml.ctl"  
PamlExecutablePath = "/home/user/bin/codeml"  
dataType = "NUC"  
defaultAAMatrix = "wag.dat"  
Flavor = "LS4"  
pThresh = "0.05"  
minTaxa = "1"  
numCores = "3"  

## Command Guide:  

| Parameter | Details |
| --- | --- |
| `listFile` |  The filename of the text document in which LS<sup>X</sup> will find the [list of genes to be analyzed](#Alignment-file-table-with-(optional)-PAML-models-of-sequence-evolution), with the (optional) model parameters. |
| `guideTree` | The filename of the document in which the [guide tree](#Guide-tree-for-likelihood-estimation) is.  |
| `CladeSpeciesFile` | The filename of the [lineage-taxon file](#-Lineage-taxon-file) |
| `GenericPamlCtrlFile` | The filename of the generic PAML control file. In the original PAML folders, these are `"baseml.ctl"` for nucleotides, and `"codeml.ctl"` for amino acids. In the examples provided with LS<sup>X</sup>, these are `"baseml.ctl"` and `"aaml.ctl"`, for nucleotides or amino acids, respectively. |
| `PamlExecutablePath` | This is the path to the PAML executable. For an analysis of nucleotide data this is `"baseml"` or `"baseml.exe"` (depending if you are on a UNIX or a Windows computer, respectively), and for amino acid data, `"codeml"` or `"codeml.exe"`. This must be the absolute path, so, on a UNIX computer it will look something like the example above (starting from your root folder, i.e. “/”). In Windows computers, paths use backslashes (“\”), and for giving file addresses into R, they must be doubled. For example, a path would look more like: `"C:\\User Files\\Program Files\\p aml4.7\\baseml.exe"` |
| `DataType` | There are two options here: `"NUC"`, if your alignments are in nucleotide or `"AA"` if they are in amino acid. Both datatypes cannot be mixed in the same LS<sup>X</sup> run (but can be done separately). |
| `DefaultAAMatrix` | This value is important only if you are running the analysis with amino acid data and you decide to use a default amino acid substitution matrix (as in [Example 1](#Example-1)). LS<sup>X</sup> will look into this field in order to know the filename of the PAML amino acid matrix that you want to use as default. This variable is ignored (and you can comment it out) if you are doing an analysis of nucleotides, or of amino acids but giving the specific matrices for each gene. |
| `Flavor` |  Here you choose whether you want to run the sequence subsampling algorithm following the LS³ (`“LS3”`) or LS⁴ (`“LS4”`) criterion. |
| `Pthresh` | LS<sup>X</sup> uses a likelihood ratio test (LRT) for determining whether a current sequence subselection evolves at a homogeneous rate. The main value that determines whether the heterogeneous lineage rates and the homogeneous lineage rate models are equal or different is the p-value resulting from the LRT. We have always used a p=0.05, but other p-values can be used. Using p-values higher than 0.05 will result in more stringent enforcement of lineage rate homogeneity. We do not recommend using lower values. |
| `MinTaxa` | When a LOI reaches this amount of taxa, no more sequences will be removed from this lineage. LOIs that have a priori less sequences than this number will not be touched. |
| `NumCores` | If you want the analysis to be parallelized, enter here the amount of cores to be used. If this entry is `“1”`, or commented out, LS<sup>X</sup> will run sequentially, on a single core. **Note: This function is still giving problems with certain computers**. |

# PAML control file
This is the `baseml.ctl` or `codeml.ctl` files of PAML. In our examples, we provide them as `“baseml.ctl”` and `“aaml.ctl”`.
