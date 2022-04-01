# Aim of project

The aim of this project is to learn how to analyze metagenomic and metatranscriptomic data. For that, metagenomic data from [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://journals.asm.org/doi/10.1128/mBio.01017-17) by Thrash et al (2017), was used to determine the different bacterioplankton lineages present in the Northern Gulf of Mexico (nGOM) "Dead Zone" and their metabolic roles using transcriptomic data.

# Background

Thrash et al used a shotgun metagenomic and metatranscriptomic approach to try to find previously identified "cosmopolitan bacterioplankton lineages that have eluded cultivation", and investigate their metabolic activity in the northern Gulf of Mexico. They used a total of six samples, four represented hypoxic profiles and 2 for oxic profiles. For this project only two samples will be used:

 **DNA Data**
 * D1 :arrow_right: oxic profile (4.12 mg/L) :arrow_right: accession number SAMN05791315 :arrow_right: SRR4342129 
 * D3 :arrow_right: hypoxic profile (0.4 mg/L) :arrow_right: accession number SAMN05791317 :arrow_right: SRR4342133

**RNA Data**
 * D1 :arrow_right: oxic profile (4.12 mg/L) :arrow_right: accession number SAMN05791321 :arrow_right: SRR4342137 
 * D3 :arrow_right: hypoxic profile (0.4 mg/L) :arrow_right: accession number SAMN05791323 :arrow_right: SRR4342139


# Analysis
| Week | Analysis | Software | Input Data | Output Data | Running time | Cores|
| :--: | :--: | :--: | :--: | :--: | :--: | :--: | 
| 1 | Quality control of untrimmed RNA | [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | FastQ |  HTML file & images | 15 minutes | 1 |
| 1 | Trimming RNA | [Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) | FastQ | FastQ | 15 minutes | 2 |
| 1 | Quality control of trimmed DNA and RNA | [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | FastQ |  HTML report & images | 15 minutes | 1 |
| 1 | DNA assembly | [Megahit](https://www.metagenomics.wiki/tools/assembly/megahit) | FastQ | Fasta | 6 hours | 2 |
| 2 | DNA assembly evaluation | [MetaQuast](http://quast.sourceforge.net/docs/manual.html#sec2.4) | Fasta | Report files | 45 minutes | 2 |
| 2 | Binning | Metabat | Fasta | Fatsa |30 minutes | 2 |
| 3 | Bin evaluation | CheckM| Fasta | Report file | 2 hours | 2 |
| 3 | Mapping RNA to bins | BWA |  Fasta/FastQ | Alignment in SAM format | 6 hours | 2 |
| 4 | Read coverage | SAMtools |   |  |2 hours | 1 |
| 4 | RNA functional and structural annotation | Prokka | Fasta | Annotations in GFF3 format & other standards-compliant output files | 1 hour | 2 |
| 4 | RNA functional annotation | EggNOGmapper|  |  | 1 hour | 1 |
| 5 | Phylogenetic placement | Phylophlan| Genome file & Multifasta (.faa) | Newick tree file & PhyloXML file | 6 hours | 2 |
| 6 | Extra analysis |  |  | |  |  |

# Data Organization 

The data in this project is stored in two main folders:

Data :arrow_right: Program output data in individual folders for each step of analysis.

Code :arrow_right: script files for pipeline steps.

The raw data is stored in a separate file, not uploaded to github.

More details about the names of the folders and the results can be found on the README.md on data folder.



