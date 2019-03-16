
## Docker

## Singularity

### Build singularity image file

```
singularity  pull docker://xie186/viewbs
```

This step will generate a file named `viewbs.simg`

### Run ViewBS

* `--bind`: mount the current directory to `/mnt`

* `--pwd`: set initial working directory for payload process inside the container

```
singularity exec --bind $PWD:/mnt/ --pwd /mnt ../../viewbs.simg ViewBS  MethOneRegion --region chr5:19497000-19499600 --sample bis_WT.tab.gz,WT --sample bis_cmt23.tab.gz,cmt23 --outdir MethOneRegion --prefix chr5_19497000-19499600 --context CHG
```
