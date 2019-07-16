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

The first column contains the alignment’s file name, the second column has the code for the model of sequence evolution as used by PAML (see Table 1 below), the third column contains a request of the gamma distribution model of site rate heterogeneity (leave blank if the gamma distribution is not needed), and the fourth column, how many gamma site rate categories you want (also leave blank if the gamma distribution is not needed). Notice that when the gamma model of site heterogeneity is not needed, the 3<sup>rd</sup> and 4<sup>th</sup> columns are left blank, but the commas must be there.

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

