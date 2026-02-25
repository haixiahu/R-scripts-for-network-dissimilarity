# **Continental-scale stability of commensalistic and mutualistic networks: species turnover drives dissimilarity despite invariant structure**

## Description of the data and file structure

Data were provided in two categories: raw data and analysis data. 

The raw data of epiphytic networks were collected from EpiG‑DB database. As this database is not yet publicly available, researchers must apply for access through its website (https://www.epigdatabase.org/).. 
The raw data of pollination networks were collected from Web‑of‑Life database.
The climate data collected from the WorldClim2 database. 

The analysis data included four components derived from our analytical process, which can be used to generate figures and tables.

### Data files and variables

#### Raw data: epiphytic_network_list.Rdata

**Description:** 
There is a matrix list (named "epiphytic_list_species") in this file.

One matrix in the list is one epiphytic network.

*One row in each matrix is one host tree species in the network;
*One column in each matrix is one epiphyte species in the network; 
*The value in cell is the number of links between host tree and epiphyte species.

#### Raw data: pollination_network_list.Rdata

**Description:** 

There is a matrix list (named "pollination_list_species") in this file.

One matrix in the list is one pollination network.

*One row in each matrix is one plant species in the network;
*One column in each matrix is one pollinator species in the network; 
*The value in cell is the number of links between plant and pollinator species.

#### Raw data: epiphytic_network_geoclimate.Rdata

**Description:** 

There is a data.frame (named "epi_site_climate") in this file.

One row is one epiphytic network.

There are 23 columns in the data.frame: 

*DATASET: the name of network;
*Latitude: the mean of Latitude information of the network site;
*Longitude: the mean of Longitude information of the network site; 
*Altitude: the mean of Altitude information of the network site;
*bio1- bio19: the mean of environment information in this site. 

#### Raw data: pollination_network_geoclimate.Rdata

**Description:** 

There is a data.frame (named "pollination_site_climate") in this file.

One row is one pollination network.

There are 23 columns in the data.frame: 

Each column has the same meaning as in 'epi_site_climate'.


#### Analysis data: epiphytic_network_metrics.RData
There is a data.frame (named "epiphytic_list_species_metrics") in this file.

One row is one epiphytic network.

There are 8 columns in the data.frame: 

*DATASET: the name of epiphytic network;
*Type: Epiphyte-Host;
*NO.row: the number of host tree species in the network;
*NO.col: the number of epiphyte species in the network; 
*connectance: one of the network structure metrics;
*NODF: one of the network structure metrics; 
*H2: one of the network structure metrics;
*modularity: one of the network structure metrics.

#### Analysis data: pollination_network_metrics.RData
There is a data.frame (named "pollination_list_species_metrics") in this file.

One row is one pollination network.

There are 8 columns in the data.frame: 

*DATASET: the name of pollination network;
*Type: Pollinator_Plant;
*NO.row: the number of plant species in the network;
*NO.col: the number of pollinator species in the network; 
*connectance: one of the network structure metrics;
*NODF: one of the network structure metrics; 
*H2: one of the network structure metrics;
*modularity: one of the network structure metrics.

#### Analysis data: epi_role_division.RData
There is a data.frame (named "epi_role_species_division") in this file.

One row is one epiphyte species.

There are 5 columns in the data.frame: 

*epi.c: the c value of the epiphyte species;
*epi.z: the z value of the epiphyte species;
*Species: epiphyte species name;
*DATASET: the name of epiphytic network;
*roles: epiphyte species' roles in the epiphytic network. 

#### Analysis data: tree_role_division.RData
There is a data.frame (named "tree_role_species_division") in this file.

One row is one host tree species.

There are 5 columns in the data.frame: 

*tree.c: the c value of the tree species;
*tree.z: the z value of the tree species;
*Species: tree species name;
*DATASET: the name of epiphytic network;
*roles: tree species' roles in the epiphytic network. 

#### Analysis data: pollinator_role_division.RData
There is a data.frame (named "pollinator_role_species_division") in this file.

One row is one pollinator species.

There are 5 columns in the data.frame: 

*pollinator.c: the c value of the pollinator species;
*pollinator.z: the z value of the pollinator species;
*Species: pollinator species name;
*DATASET: the name of pollination network;
*roles: pollinator species' roles in the pollination network. 

#### Analysis data: plant_role_division.RData
There is a data.frame (named "plant_role_species_division") in this file.

One row is one plant species.

There are 5 columns in the data.frame: 

*plant.c: the c value of the plant species;
*plant.z: the z value of the plant species;
*Species: plant species name;
*DATASET: the name of pollination network;
*roles: plant species' roles in the pollination network. 

#### Analysis data: epiphytic_network_betaDiv.RData
There is a data.frame (named "betaDiv_epiphytic_climate_distance_species") in this file.

One row is one pairwise networks.

There are 13 columns in the data.frame: 

*i: one network name;
*j: the other network name;
*S: the dissimilarity in species composition;
*OS: the dissimilarity explained by “rewiring” among shared species, referred to as "RW" in main text;
*WN: the dissimilarity between the two networks; 
*ST: the dissimilarity explained by difference in species turnover; 
*ST_WN: the ST/WN ratio; 
*distance: the geographical distance between two network site; 
*Datapair: the combined name of two networks;
*distance_bio1: the difference of bio1 (AMT, annual mean temperature) between two network site;
*distance_bio4: the difference of bio4 (TS, temperature seasonality) between two network site;
*distance_bio12: the difference of bio12 (AP, annual precipitation) between two network site;
*distance_bio15: the difference of bio15 (PS, precipitation seasonality) between two network site.


#### Analysis data: pollination_network_betaDiv.RData
There is a data.frame (named "betaDiv_pollination_climate_distance_species") in this file.

One row is one pairwise networks.

There are 13 columns in the data.frame: 

Each column has the same meaning as in 'betaDiv_epiphytic_climate_distance_species'


#### Analysis data: epiphytic_network_betaDiv_divided.RData
There is a data.frame (named "epiphytic_betaDiv_divided_species") in this file.

One row is one pairwise networks.

There are 13 columns in the data.frame: 

*i: one network name;
*j: the other network name;
*S_epiphyte: the dissimilarity in epiphyte species composition;
*WN_epiphyte: the dissimilarity from epiphyte species when hosts were same in the two networks; 
*OS_epiphyte: the dissimilarity explained by “rewiring” among shared epiphyte species, referred to as "RW" in our main text;
*ST_epiphyte: the dissimilarity explained by difference in epiphyte species turnover; 
*ST_WN_epiphyte: the ST/WN ratio when hosts were same; 
*S_host: the dissimilarity in host species composition;
*WN_host: the dissimilarity from host species when epiphytes were same in the two networks; 
*OS_host: the dissimilarity explained by “rewiring” among shared host species, referred to as "RW" in our main text;
*ST_host: the dissimilarity explained by difference in host species turnover; 
*ST_WN_host: the ST/WN ratio of host when epiphytes were same; 
*distance: the geographical distance between two network site.


#### Analysis data: pollination_network_betaDiv_divided.RData
There is a data.frame (named "pollination_betaDiv_divided_species") in this file.

One row is one pairwise networks.

There are 13 columns in the data.frame: 
*i: one network name;
*j: the other network name;
*S_polinator: the dissimilarity in polinator species composition;
*WN_polinator: the dissimilarity from polinator species when plants were same in the two networks; 
*OS_polinator: the dissimilarity explained by “rewiring” among shared polinator species, referred to as "RW" in our main text;
*ST_polinator: the dissimilarity explained by difference in polinator species turnover; 
*ST_WN_polinator: the ST/WN ratio when plants were same; 
*S_plant: the dissimilarity in plant species composition;
*WN_plant: the dissimilarity from plant species when polinators were same in the two networks;
*OS_plant: the dissimilarity explained by “rewiring” among shared plant species, referred to as "RW" in our main text;
*ST_plant: the dissimilarity explained by difference in plant species turnover;
*ST_WN_plant: the ST/WN ratio of host when polinators were same; 
*distance: the geographical distance between two network site.

#### Analysis data: zeta_epiphytic_pollination.RData
There is a data.frame (named "zeta_epiphytic_pollination") in this file.

One row is one combination of multiple networks.

There are 8 columns in the data.frame: 
*order: the number of networks in comparison;
*idx: different network combinations with the same number of networks;
*zeta_cc: total multiple network dissimilarity;
*zeta_sp: pure species tunrover component;
*zeta_rw: pure rewiring component;
*zeta_sp_rw: mixed component;
*zeta_dist: distance between sites;
*net_type: epiphytic and pollination network.

------------------------------------------------------------------------

# System requirements

## **Operating system**

-   Windows 11.

## **Hardware**

-   CPU: 64-bit (ARM64 or x86_64)

-   RAM: \>8GB recommended

# Installation guide

## **Instruction**

-   Download and install R v 4.5.1 (<https://cloud.r-project.org>)

------------------------------------------------------------------------

## Code

The R codes is provided in "R_Script_NC.qmd", which was written in **R Markdown (Quarto)** format. 

After downloading both data file and code file, open `R_Script_NC.qmd` in **RStudio**.

Set the working directory to `data_files`, and then run the code chunks sequentially to reproduce the results.

The packages used in the scripts are: 
bipartite, igraph, dplyr, tidyverse, ggplot2, ggsci, rnaturalearth, rnaturalearthdata, ggspatial, sf, ggpubr, patchwork, utils, car, rstatix

The code was organized into three chapters to ensure reproducibility of data analysis and figure generation.

**Chapter I**
1.1 Load all required packages
1.2 Set working directory to demo_folder
1.3 Import data

**Chapter II**
2.1 structure metrics analysis
2.1.1 epiphytic network
2.1.2 pollination network

2.2 species role analysis
2.2.1 epiphytic network
2.2.2 pollination network

2.3 pairwise dissimilarity analysis
2.3.1 epiphytic network
2.3.2 pollination network

2.4 multi-site dissimilarity analysis
2.4.1 write the intdiv_zeta function
2.4.2 epiphytic network
2.4.3 pollination network

**Chapter III**
3.1 combine eiphytic and pollination network analysis data
3.2 Figures and Tables in main manuscript
3.3 Figures and Tables in supplementary materials