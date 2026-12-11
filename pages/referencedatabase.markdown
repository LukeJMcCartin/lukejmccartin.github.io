---
layout: page
title: 28S eDNA Reference Database
permalink: /referencedatabase/
---

This page contains the most up-to-date version of a curated 28S eDNA reference database that accompanies the [PCR primers](https://doi.org/10.7717/peerj.18607) I designed for metabarcoding the 28S gene in anthozoan corals (stony corals, black corals, and octocorals). The utility of this primer set has also been demonstrated for [ctenophores and medusozoans](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2025.1535149/full) and calcareous sponges. 

![28S eDNA Primers]({{ '/assets/img/primers.png' | relative_url }})

The database itself is hosted and updated in a [GitHub repository](https://github.com/LukeJMcCartin/Anthozoan-Coral-eDNA-Metabarcoding-Bioinformatics-Analysis). The database has been updated previously with publication of [McCartin et al., 2026; Molecular Ecology Resources](https://doi.org/10.1111/1755-0998.70130). Now that more 28S barcoding data is being generated to study corals, for the foreseeable future the database will be updated on a biannual basis and whenever I am aware of large submissions of 28S data to GenBank.

The database consists of 28S sequences deposited into GenBank, so it is entirely publicly available data. If you have data to contribute, then the easiest way to do this is to upload it to GenBank and make it publicly available.

## Using the reference database

The GitHub repository contains a number of useful resources to use the reference database: 

- the database .fasta and .csv files
- a BLAST database with the most updated version of the reference database
- bash and R scripts to assign taxonomy using the database and BLAST. 

All of these files are available for download together. 

To use the reference database and scripts, <a href="{{ '/assets/reference_database.zip' | relative_url }}" download>download</a> the zipped folder, unzip it, and run the bash scripts in that folder using a terminal. 

A test dataset of representative sequences from an eDNA study is included so you can see the .fasta format required. 

The bash and R scripts also require a number of dependencies. For now, these dependencies are rather strict and must be installed in a specific way.

First, you'll need to have [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) installed on your computer, and you'll need to make an environment with [blast](https://anaconda.org/channels/bioconda/packages/blast/overview) installed. If you already have conda or mamba installed, you can create the blast environment like this.

```bash
mamba create -n blast_env -c conda-forge -c bioconda blast
```

If you don't have mamba installed yet, I'd suggest you install mamba following the [instructions online](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html), and then you should be able to create the environment.

You also need to have R installed on your computer. You can install the latest version of R following the [instructions online](https://www.r-project.org/). Once you've downloaded R, you will also need to download the R packages 'tidyverse', 'taxize', and 'robis'. Installing R packages is explained [here](https://www.r-bloggers.com/2010/11/installing-r-packages/) and involves using the command install.packages("your_package").

Once you have the BLAST environment, R, and the R packages installed, the script should run. The script is run in a terminal using the following command from the directory you downloaded.

```bash

bash BLAST_taxonomic_classification_20261210.sh

```

Once you run the script, you will be prompted twice. 

First, you will enter the path of your file that contains your eDNA OTUs or ASVs in .fasta format. For testing, the path is ./PR_rep-seqs_test.fasta.

Second, you will be asked to provide the [ISO Sea Area](https://www.marineregions.org/gazetteer.php?p=browser) where your samples were taken. Currently, only a single region can be provided. 

This input is required by the robis package which checks the [Ocean Biodiversity Information System](https://obis.org/) for records of each family, genus, and species detected in your sample for the region where you collected the sample. For the example, this region is Caribbean Sea. 

Once you get the script to run, it should create two files: 1) all of the top BLAST hits for each ASV/OTU sequence and 2) a shared taxonomy table based on those BLAST hits with flags for whether or not that taxonomic assignment has been recorded in your region of interest.