
> This is for the issue of perl versions. 

## Install `perlbrew`
```
sudo apt install perlbrew
```

## see which Perl versions are available for installation

```
perlbrew available
perlbrew list
```

## Install a specific version

```
perlbrew install perl==5.24.1
perlbrew install-cpanm

```

## Change Perl version

```
perlbrew use perl-5.24.1
```

## Check installed modules

```
perlbrew list-modules
```

## Install R packages

```
cpanm Getopt::Long::Subcommand
cpanm Getopt::Long
cpanm Bio::DB::HTS::Tabix 
cpanm Bio::SeqIO
```
## How To Reinstall All Modules On New Perl

```
perlbrew clone-modules 5.24.1 5.18.2
```

## Perl 
```
perlbrew help list-modules
perlbrew help exec
perlbrew help clone-modules
```