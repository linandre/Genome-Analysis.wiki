# Aim of project

The aim of this project is to learn how to analyze metagenomic and metatranscriptomic data. For that, metagenomic data from [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://journals.asm.org/doi/10.1128/mBio.01017-17) by Thrash et al (2017), was used to determine the different bacterioplankton lineages present in the Northern Gulf of Mexico (nGOM) "Dead Zone" and their metabolic roles using transcriptomic data.

# Background

Thrash et al used a shotgun metagenomic and metatranscriptomic approach to try to find previously identified "cosmopolitan bacterioplankton lineages that have eluded cultivation", and investigate their metabolic activity in the northern Gulf of Mexico.

# Analysis
| Week | Analysis | Software | Input Data | Output Data | Running time | Cores|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | 
| 1 | Quality control of untrimmed RNA | FastQC | FastQ |  HTML file | 15 minutes | 1 |
| 1 | Trimming RNA | [Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) | FastQ | FastQ | 15 minutes | 2 |
| 1 | Quality control of trimmed DNA and RNA | FastQC | FastQ |  HTML report | 15 minutes | 1 |
| 1 | DNA assembly | Megahit | FastQ | Fasta | 6 hours | 2 |
| 2 | DNA assembly evaluation | Quast | Fasta | Report files | 45 minutes | 2 |
| 2 | Binning | Metabat | Fasta | Fatsa |30 minutes | 2 |
| 3 | Bin evaluation | CheckM| Fasta | Report file | 2 hours | 2 |
| 3 | Mapping RNA to bins | BWA |  Fasta/FastQ | Alignment in SAM format | 6 hours | 2 |
| 4 | Read coverage | SAMtools |   |  |2 hours | 1 |
| 4 | RNA functional and structural annotation | Prokka | Fasta | Annotations in GFF3 format & other standards-compliant output files | 1 hour | 2 |
| 4 | RNA functional annotation | EggNOGmapper|  |  | 1 hour | 1 |
| 5 | Phylogenetic placement | Phylophlan| Genome file & Multifasta (.faa) | Newick tree file & PhyloXML file | 6 hours | 2 |
| 6 | Extra analysis |  |  | |  |  |
