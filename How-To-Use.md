## Contents
1. [Overview](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#Scripts/Overview)
2. [Requirements](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#Requirements)
3. [Scripts & Dockerfiles](https://github.com/elkebir-group/CORSID-container/wiki/How-To-Use#Scripts-&-Dockerfiles)

## Overview
This wiki contains information on how to run CORSID and CORSID-Viz on a Docker container. After building the CORSID and CORSID_Viz Docker images, you can call `workflow.sh` to run the entire workflow from start to finish.

The workflow of the scripts is the following: `CORSID` &#8594; `CORSID-Viz` &#8594; `BLAST`

## Requirements
### To Install

To use the scripts and Dockerfiles, you will need to have Docker installed on your machine.

### File/Directory Structure



## Scripts & Dockerfiles
### workflow.sh
After building the CORSID and CORSID_Viz Docker images, `workflow.sh` can be run to start the full CORSID workflow from CORSID to the interactive visualization to BLAST.

### build_corsid.sh
### corsid.dockerfile
### build_corsid_viz.sh
### corsid_viz.Dockerfile




