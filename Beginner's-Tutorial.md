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

Once the template is loaded, we can load in our example sequence data.  In our case, this data is stored a FASTA file, the first few lines of which look like this:
```
> CY003176_USA_2002.11780822
-----------GGGATAATTCTATTAACCATGAAGACTATCATTGCTTTGAGCTACATTT
> CY000441_USA_2002.0109589
--CAAAAGCAGGGGATAATTCTATTAACCATGAAGACTATCATTGCTTTGAGCTACATTT...
> CY019141_USA_2004.97808219
------------------TTCTATTAACCATGAAGACTATCATTGCTTTGAGCTACATTC...
> CY001096_USA_2003.9260274
---------------------TATTAACCATGAAGACTATCATTGCTTTGAGCTACATTC...
> CY010084_NewZealand_2005.62739726
---------------------TATTAACCATGAAGACTATCATTGCTTTGAGCTACATTC...
> CY007387_NewZealand_2004.63287671
---------------------TATTAACCATGAAGACTATCATTGCTTTGAGCTACATTC...
> CY012432_NewZealand_2000.81643836
---------------------------CCATGAAGACTATCATTGCTTTGAGCTACATTT...
```
The lines beginning with ">" are labels for the sequences immediately following.  In general, these labels have no special format, but in this file each label is a "_"-delimited triple.  The first element of each triple is the GenBank accession number of the sequence, the second is the geographical region from which it was sampled, and the third is the time at which it was sampled measured in calendar years or fractions thereof.  (The ellipses are not in the file, but are used here to indicate that sequence has been truncated.)


  To load this file, open the *File* menu and select *Import alignment*.  This will open a file selection dialog box.  The example influenza sequence data file is named `h3n2.fna` and can be found in the following directory:

    `PREFIX/2.2/MultiTypeTree/examples/`

where PREFIX depends on your platform:

* For Linux, PREFIX is `$HOME/.beast`
* For Mac OS X, PREFIX is `$HOME/Library/Application Support/BEAST`
* For Windows, PREFIX is `$HOME\BEAST`

In all cases, `$HOME` refers to your home directory.

Once this file is loaded, your BEAUti screen should look something like the following:
[[images/SeqsLoaded.png]]