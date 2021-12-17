Welcome to the CORSID-container wiki! This wiki is a brief tutorial on how to use the CORSID-container.

## Contents

1. [Overview](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#Overview)

2. [Requirements](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#Requirements)

    1. [To Install](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#to-install)

    2. [Directory Structure](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#directory-structure)

3. [Scripts & Dockerfiles](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#scripts--dockerfiles)

    1. [workflow.sh](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#workflowsh)

    1. [build_corsid.sh](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#build_corsidsh)

    2. [corsid.dockerfile](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#corsiddockerfile)

    1. [build_corsid_viz.sh](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#build_corsid_vizsh)

    2. [corsid_viz.Dockerfile](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use/#corsid_vizdockerfile)



## Overview
This wiki contains information on how to run CORSID and CORSID-Viz on a Docker container. After building the CORSID and CORSID_Viz Docker images, you can call `workflow.sh` to run the entire workflow from start to finish. 

The workflow of the scripts is the following: `CORSID` &#8594; `CORSID-Viz` &#8594; `BLAST`

After CORSID finishes, the output is passed to [CORSID-viz](https://github.com/elkebir-group/CORSID-viz) and run through [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi).

## Requirements
### To Install

To use the scripts and Dockerfiles, you will need to have Docker installed on your machine.

### Directory Structure

You will need the following directory structure for the full CORSID workflow to execute successfully. Currently, we are using sequence `NC_045512` but will be making modifications later to support more sequences.

```
project
│   build_corsid.sh
│   build_corsid_viz.sh
│   corsid.dockerfile
│   corsid_viz.Dockerfile
│   workflow.sh    
│
└───test
    │   NC_045512.fasta
    │   NC_045512.gff
```

## Scripts & Dockerfiles
### workflow.sh
After building the CORSID and CORSID_Viz Docker images, `workflow.sh` can be run to start the full CORSID workflow from CORSID to the interactive visualization to BLAST.

### build_corsid.sh
This script will run the Docker `build` command needed to build the corresponding Docker image for CORSID

### corsid.dockerfile
This Dockerfile corresponds to the image needed to run CORSID.

### build_corsid_viz.sh
This script will run the Docker `build` command needed to build the corresponding Docker image for CORSID-viz

### corsid_viz.Dockerfile
This Dockerfile corresponds to the image needed to run CORSID-viz after receiving output from the CORSID Docker image.

If this Docker image is run through `workflow.sh` and the CORSID image fails to run, this will not be run.




