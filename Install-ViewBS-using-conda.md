
## Install `conda` 

First you need to install `conda` following the instructions here: https://conda.io/projects/conda/en/latest/user-guide/install/index.html#id2

## Installation with `conda`

```
conda env create --name env_ViewBS --file environment.yaml
source activate env_ViewBS
cpanm Getopt::Long::Subcommand
```