# **Background**

This project is based on the paper by Thrash et al (2017): [Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”](https://journals.asm.org/doi/10.1128/mBio.01017-17). 

They used a shotgun metagenomic and metatranscriptomic approach to try to find previously identified "cosmopolitan bacterioplankton lineages that have eluded cultivation", and investigate their metabolic activity in the northern Gulf of Mexico.

# Analysis
| Week | Analysis | Program | Time|
| :--: | :--: | :--: | :--: |
| 1 | Quality control of untrimmed RNA |FastQC | 20 minutes |
| 1 | Trimming RNA | Trimmomatic | 15 minutes |
| 1 | Quality control of trimmed DNA and RNA |FastQC | 20 minutes |
| 1 | DNA assembly | Megahit | 6 hours |
| 2 | DNA assembly evaluation | Quast | 45 minutes |
| 2 | Binning | Metabat | 30 minutes |
| 3 | Bin evaluation | CheckM| 2 hours |
| 3 | Mapping RNA to bins | BWA & samtools?| 6 hours |
| 4 | Read coverage | samtools | 2 hours |
| 4 | RNA functional and structural annotation | Prokka | 1 hour |
| 4 | RNA functional annotation | EggNOGmapper| 1 hour |
| 5 | Phylogenetic placement | PhyloPhlan| 6 hours |
| 6 | Extra analysis | |  |
