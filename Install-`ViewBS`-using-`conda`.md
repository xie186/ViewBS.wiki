
## Installation with `conda` from `requirement.txt`

```
## Replace <env> with a name you want:
conda create --name <env> --file requirement.txt
source activate <env>
cpanm Getopt::Long::Subcommand
```

## Installation with `conda` from scratch

```
conda create -n ViewBS
source activate ViewBS
conda install -c conda-forge perl==5.22.0.1
conda install -c bioconda r-pheatmap
conda install -c r r-ggplot2
conda install -c r r-reshape2
conda install -c conda-forge r-cowplot
conda install -c bioconda perl-bio-db-hts
conda install -c bioconda perl-bioperl
cpanm Getopt::Long::Subcommand
```