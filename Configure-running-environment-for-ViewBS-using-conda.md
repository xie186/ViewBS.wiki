
## Install `conda` 

First you need to install `miniconda` following the instructions here: 
https://conda.io/en/latest/miniconda.html

## Installation with `conda`

```
cd <ViewBS_dir>/
conda env create --name env_ViewBS --file environment.yaml
source activate env_ViewBS
cpanm Getopt::Long::Subcommand
```

## Download the latest version of `ViewBS` here

https://github.com/xie186/ViewBS/releases/latest

```
source activate env_ViewBS
./ViewBS
```
