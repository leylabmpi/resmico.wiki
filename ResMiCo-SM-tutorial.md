# ResMiCo-SM tutorial

ResMiCo-SM can be used for the following applications:

* generate synthetic training and test datasets, as used for ResMiCo training/testing 
* creating feature tables for real datasets, which can then be used for ResMiCo contig misassembly prediction

ResMiCo-SM utilizes [snakemake](https://snakemake.readthedocs.io/en/stable/) for straight-forward large-scale dataset
generation on high performance computational infrastructures. 

For general info on running ResMiCo-SM, see the [README](https://github.com/leylabmpi/ResMiCo/tree/master/ResMiCo-SM).

# Install

See the [ResMiCo-SM README](https://github.com/leylabmpi/ResMiCo/tree/master/ResMiCo-SM).

# Creating a training dataset

## Reference genomes 

Download a set of 10 reference genomes:

```
wget http://ftp.tue.mpg.de/ebio/projects/ResMiCo/genomes_n10.tar.gz
tar -pzxvf genomes_n10.tar.gz
```

The `config.yaml` in the ResMiCo-SM base directory should already be configured properly:

```
# Input table
## Table of genomes
genomes_file: genomes_n10/genomes.tsv

# Output directory
output_dir: tests/output/n10/

[...]
```

You can adjust the config.yaml parameters as you'd like (see `params:` further down in the config). 

## Run

To get a preview of the ResMiCo-SM run: 

```
snakemake --use-conda -j 4 -Fqn
```

See `snakemake -h` for info on the parameters used (e.g., `-Fqn`).

> Make sure that the appropriate conda environment is activated in order to use snakemake!

To run the workflow:

```
snakemake --use-conda -j 4 -F
```

# Generate feature table for a real metagenome dataset

TODO

