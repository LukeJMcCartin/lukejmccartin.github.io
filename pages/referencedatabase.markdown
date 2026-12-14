---
layout: page
title: 28S eDNA Reference Database
permalink: /referencedatabase/
---

This page contains information regarding the most up-to-date version of a curated 28S eDNA reference database that accompanies the [PCR primers](https://doi.org/10.7717/peerj.18607) I designed for metabarcoding the 28S gene in anthozoan corals (stony corals, black corals, and octocorals). The utility of this primer set has also been demonstrated for [ctenophores and medusozoans](https://www.frontiersin.org/journals/marine-science/articles/10.3389/fmars.2025.1535149/full) and calcareous sponges. 

![28S eDNA Primers]({{ '/assets/img/primers.png' | relative_url }})

The database itself is hosted and updated in a [GitHub repository](https://github.com/LukeJMcCartin/Anthozoan-Coral-eDNA-Metabarcoding-Bioinformatics-Analysis). The database has been updated previously with publication of [McCartin et al., 2026; Molecular Ecology Resources](https://doi.org/10.1111/1755-0998.70130). Now that more 28S barcoding data is being generated to study corals, for the foreseeable future the database will be updated on a biannual basis and whenever I am aware of large submissions of 28S data to GenBank.

The database consists of 28S sequences deposited into GenBank, so it is entirely publicly available data. If you have data to contribute, then the easiest way to do this is to upload it to GenBank and make it publicly available.

## Using the reference database

The GitHub repository contains a number of useful resources to use the reference database: 

- the database .fasta and .csv files
- a BLAST database with the most updated version of the reference database
- bash and R scripts to assign taxonomy using the database and BLAST. 

The reference database is available for <a href="{{ '/assets/edna_reference_database_20261210.zip' | relative_url }}" download>download here</a>. 

You can use the reference database by conducting a BLAST search and assigning taxonomy based on the BLAST results using the R shiny app below. 

For the time being, the blast search should be run in the command line and the output must follow a strict tab-delimited format for it to work with the shiny app. Run a BLAST search on your computer using the following command from within the unzipped directory that you downloaded.

```bash
blast blastn -db ./blast_database/28S_GenBank_20261208 -query ./YOUR_FILE_WITH_ASVS.fasta -outfmt "6 qseqid qlen sseqid slen length qcovs pident evalue" -max_target_seqs 10 -max_hsps 1 -out blast_results.txt
```

To analyze the BLAST results and assign taxonomy to your 28S barcodes, the shiny app requires two inputs.

First, your BLAST results, which you are prompted to upload in the app.

Second, you must provide the [ISO Sea Area](https://www.marineregions.org/gazetteer.php?p=browser) where your samples were taken. Currently, only a single region can be provided, and the input must be typed exactly and is case sensitive. Examples include the "Caribbean Sea" and the "Gulf of Mexico". Any region in the gazetteer that is labled as the "IHO Sea Area" will work.

This input is required by the robis package which checks the [Ocean Biodiversity Information System](https://obis.org/) for records of each family, genus, and species detected in your sample for the region where you collected the sample.

<iframe src="https://lukemccartin.shinyapps.io/blasttopshared/" 
        style="border: none; width: 100%; height: 800px;" 
        allowfullscreen>
</iframe>