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

# Setting up the analysis using BEAUti

## Loading the Template

From the *File* menu, select *Template* and then choose *MultiTypeTree*:
[[images/MultiTypeTreeTemplate.png]]

## Loading the data

Once the template is loaded, we can load in our example sequence data by once again opening the *File* menu and selecting *Import alignment*.  This will open a file selection dialog box.  The example influenza sequence data file is named `h3n2.fna` and can be found in the following directory:

    `PREFIX/2.2/MultiTypeTree/examples/`

where PREFIX depends on your platform:

* For Linux, PREFIX is `$HOME/.beast`
* For Mac OS X, PREFIX is `$HOME/Library/Application Support/BEAST`
* For Windows, PREFIX is `$HOME\BEAST`

In all cases, `$HOME` refers to your home directory.

Once this file is loaded, your BEAUti screen should look something like the following:
[[images/SeqsLoaded.png]]