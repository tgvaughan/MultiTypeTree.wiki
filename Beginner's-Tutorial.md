# Introduction

In this tutorial, we will use the [BEAST 2](http://www.beast2.org/) package [MultiTypeTree](http://compevol.github.io/MultiTypeTree) to perform a Bayesian phylogenetic analysis of an influenza data set using the structured coalescent model.

## Software Requirements

In order to proceed, ensure you have the latest version (2.2 or later) of [BEAST 2](http://www.beast2.org/) installed.  To analyze the inference results you'll also need a recent version of [Tracer](http://tree.bio.ed.ac.uk/software/tracer/).

## Installing the MultiTypeTree package

You can easily install this package via BEAUti's package manager.  To do this, follow these steps:

1. Start BEAUti
2. From the *File* menu, select *Manage packages*.
3. Find "MultiTypeTree" in the list of packages shown, select it and then click "Install/Upgrade":

[[images/PackageManager.png]]

4. **Restart BEAUti.**  This is very important.  Strange behaviour will result if you do not restart the program.

## Setting up an analysis using BEAUti

5. From the *File* menu, select *Template* and then choose *MultiTypeTree* from the menu as shown below:
[[images/MultiTypeTreeTemplate.png]]