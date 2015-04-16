# Table of Contents

- [Overview](#overview)
  - [Description](#description)
  - [Processing pipeline](#processing-pipeline)
- [Dependencies](#dependencies)
- [Installation](#installation)

## Overview

### Description

Camera pointcloud procedures

### Processing pipeline

1. __pointcloud-dependencies__ : Dependencies checker
2. __pointcloud-merge-lr__ : LEFT/RIGHT tiles merger
3. __pointcloud-openmvg-list__ : lists.txt generator using [listOMVG](https://github.com/FoxelSA/listOMVG)
4. __pointcloud-openmvg-matches__ : Keypoint matcher using [openMVG](https://github.com/baritone/openMVG)
5. __pointcloud-openmvg-rig__ : Point cloud generator using [openMVG](https://github.com/baritone/openMVG)
6. __pointcloud-densify-export__ : PMVS format exporter using [openMVG](https://github.com/baritone/openMVG)
7. __pointcloud-densify__ : Pointcloud densifier using [pmvs](https://github.com/pmoulon/CMVS-PMVS)

## Dependencies

pointcloud-procedures has been tested on Ubuntu 14.04 LTS and comes with the following package dependencies:

* __[openMVG](https://github.com/baritone/openMVG)__ : *Git repository*
* __[cmvs & pmvs](https://github.com/pmoulon/CMVS-PMVS)__ : *Git repository*
* __[gnoproj](https://github.com/FoxelSA/gnoproj)__ : *Git repository*
* __[listOMVG](https://github.com/FoxelSA/listOMVG)__ : *Git repository*
* __[pychecktiff](https://github.com/FoxelSA/pychecktiff)__ : *Git repository*
* __parallel__ : *sudo apt-get install parallel*
* __imagemagick__ : *sudo apt-get install imagemagick*

## Installation

Clone the repository using the following command:

    $ git clone --recursive https://github.com/FoxelSA/pointcloud-procedures.git

Cd to cloned repository

    cd pointcloud-procedures

Compile pointcloud-procedures

    make all