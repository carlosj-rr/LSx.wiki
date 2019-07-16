# Download and installation
* Download the R script `LSx_v1.1.R` and the LS<sup>X</sup> input file `LSx_input_file.txt`
* _**DONE!**_ (LS<sup>X</sup> runs directly through the `Rscript` or `Rscript.exe` scripting front-end, see 'Running' below)

Check Dependencies


# Input files
* **Gene sequence alignments**, each as an independent file in PHYLIP interleaved format. Taxa names of less than 10 characters must identical across gene datasets, unique within a gene dataset, and no name is a subset of another name (details in formatting section).
* The **list of gene alignment files** to be analyzed, with (optionally) the model of sequence evolution; in raw text, with comma-delimited columns if needed (details in formatting section).
*  **Guide tree** in Newick format, rooted, with a polytomy at the base of the lineages of interest (details in formatting section).
* **Lineage-taxon file** in raw text format, with comma-delimited columns (details in formatting section).
* **LS<sup>X</sup> input file** with the values for your current run (details in the commands section).
* **PAML control files**. These are baseml.ctl or codeml.ctl (aaml.ctl in the LS<sup>X</sup> example files).

# Running

Linux/Mac command:

`Rscript LSx_v1.1.R LSx_input_file.txt`

Windows command:

`Rscript.exe LSx_v1.1.R LSx_input_file.txt`