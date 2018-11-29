# WARNING
**This tutorial is out-of-date.**  It is being kept here for archival purposes only.  For current information on how to set up BASTA analyses, refer to the [BASTA web page](https://bitbucket.org/nicofmay/basta-bayesian-structured-coalescent-approximation).

# Introduction 

Nicola De Maio and colleagues have developed and implemented an an extremely
useful approximation to the full coalescent and implemented it as a BEAST 2
package named BASTA. (Read
[the paper](http://dx.doi.org/10.1371/journal.pgen.1005421)
and visit the
[web page](https://bitbucket.org/nicofmay/basta-bayesian-structured-coalescent-approximation).)
The approximation allows BASTA to avoid sampling
individual migration histories, which can dramatically speed up the analysis -
particularly large numbers of demes are involved.

As BASTA is still a very new package, it does not yet allow users to set up
analyses using the BEAUti GUI interface.  In order to use BASTA you will
therefore need to directly edit the BEAST XML input script.  This tutorial outlines a
procedure for modifying the XML file for a MultiTypeTree analysis generated
using BEAUti so that the BASTA package is used instead.

**WARNING:** This is a short tutorial that follows on from the
[[Beginner's Tutorial (short version)|Beginner's-Tutorial-(short-version)]] and
uses files generated during the course of that tutorial. It is therefore
essential that you complete the short version of the Beginner's Tutorial first.

## Software Requirements

This tutorial has exactly the same software requirements as the
[[Beginner's Tutorial (short version)|Beginner's-Tutorial-(short-version)]].

## Installing BASTA

As for MultiTypeTree, installation of BASTA is accomplished via BEAUti's
package manager.  Simply start BEAUti, then select File->"Manage Packages". Now
find and select BASTA in the table, then click Install/Upgrade:

[[images_tutorial_BASTA/install_basta.png]]

# Modifying the XML

As part of the last tutorial, you generated a BEAST 2 XML file named
`h3n2_2deme.xml`. Create a copy of this file named `h3n2_2deme_BASTA.xml` and open it using
your favourite text editor. All subsequent edits will be done to this file.

**WARNING:** Microsoft Word is _not_ a text editor in the sense that I mean
here. Instead, I am referring to software that reads and writes plain ASCII or
UTF-8 text.  Unless you're running something very interesting indeed, you will
almost certainly have such a program already installed on your system (e.g.
Notepad under Windows, nano or vi under GNU/Linux, the plain text mode of
TextEdit under OS X). In any case, by googling
[text editor](https://www.google.co.nz/search?q=text+editor)
you should be easily able to find something for your system that includes
slightly fancier but hugely useful features such as syntax highlighting and
automatic indenting.

## Updating the tree

Search the XML file for the `<state>` element.  This begins on a line starting
with the opening tag

```xml
    <state id="state" storeEvery="5000">
```

This is the section of the XML that defines the objects and parameters
(generally known as `StateNodes` in BEAST 2 nomenclature) that are to be
inferred. The first of these is the tree, whose definition starts just below
the opening of the `<state>` element:

```xml
<stateNode id="Tree.t:h3n2_2deme" spec="beast.evolution.tree.StructuredCoalescentMultiTypeTree">
    <migrationModel id="migModelInit.t:h3n2_2deme" spec="beast.evolution.tree.SCMigrationModel">
        <parameter id="RealParameter.0" dimension="2" estimate="false" name="rateMatrix">1.0 1.0</parameter>
        <parameter id="RealParameter.01" dimension="2" estimate="false" name="popSizes">1.0 1.0</parameter>
    </migrationModel>
    ...
```

The first changes we need to make are to replace
`StructuredCoalescentMultiTypeTree` with
`StructuredCoalescentMultiTypeTreeVolz` on the first line and on the remaining
lines to replace all ocurrences of `migrationModel` and `SCMigrationModel` with
`migrationModelVolz` and `MigrationModelVolz`, respectively.

## Updating the tree prior

Next, search the XML file for "structuredCoalescent".  That should take you to
the following `<distribution>` element which defines the approximate structured
coalescent tree prior:

```xml
<distribution id="structuredCoalescent.t:h3n2_2deme" spec="multitypetree.distributions.StructuredCoalescentTreeDensity" multiTypeTree="@Tree.t:h3n2_2deme">
    <migrationModel id="migModel.t:h3n2_2deme" spec="beast.evolution.tree.SCMigrationModel" popSizes="@popSizes.t:h3n2_2deme" rateMatrix="@rateMatrix.t:h3n2_2deme"/>
</distribution>
```
In the first line, change
`multitypetree.distributions.StructuredCoalescentTreeDensity` to
`multitypetreeVolz.distributions.StructuredCoalescentTreeDensityVolz` and the
attribute name `multiTypeTree` to `multiTypeTreeVolz`.

In the second line, change the tag name `migrationModel` to
`migrationModelVolz` and replace `beast.evolution.tree.SCMigrationModel` with
`beast.evolution.tree.MigrationModelVolz`.

## Updating the operators

Further on in the file, you should find a list of `<operator>` elements.
We're going to replace the operators that deal specifically with the tree. To do this, delete the range of operator elements from the first (with the attribute `id="STX.t:h3n2_2deme`) to the
end of the element with the attribute `id="MTTUpDown.t:h3n2_2deme`, inclusive.

In place of these operators, add the following lines:

```xml
<operator spec='multitypetreeVolz.operators.TypedSubtreeExchangeVolz' id='STX'
    weight="10" multiTypeTree="@Tree.t:h3n2_2deme" migrationModel="@migModel.t:h3n2_2deme"/>
<operator spec="multitypetreeVolz.operators.TypedWilsonBaldingVolz" id="TWB"
    weight="10" multiTypeTree="@Tree.t:h3n2_2deme" migrationModel="@migModel.t:h3n2_2deme" alpha="0.2"/>
<operator spec="multitypetreeVolz.operators.MultiTypeUniformVolz" id="MTU"
    weight="10" multiTypeTree="@Tree.t:h3n2_2deme" includeRoot="true" rootScaleFactor="0.9"/>
<operator spec="multitypetreeVolz.operators.MultiTypeTreeScaleVolz" id="MTTS2"
    weight="10" multiTypeTree="@Tree.t:h3n2_2deme" scaleFactor="0.98" useOldTreeScaler="true"/>
```

## Updating the loggers

We now need to modify some of the lines which tell BEAST how to write the
output to disk. These are the `<logger>` elements that immediately follow the
final `<operator>` element.

To do this, find and delete the five lines contained within the first
`<logger>` element that have attributes `id="typeLengths.t:h3n2_2deme"`,
`id="changeCounts.t:h3n2_2deme"`, `id="nodeTypeCounts.t:h3n2_2deme"`,
`id="rootTypeLogger.t:h3n2_2deme"` and `id="migModelLogger.t:h3n2_2deme"`. In
their place, add the following lines:

```xml
<log id="rootTypeLogger.t:h3n2_2deme" spec="multitypetreeVolz.util.TreeRootTypeLoggerVolz"
    structuredCoalescentTreeDensityVolz="@structuredCoalescent.t:h3n2_2deme"/>
<log id="changeCounts.t:h3n2_2deme" spec="multitypetreeVolz.util.MigrationCountsLoggerVolz"
    density="@structuredCoalescent.t:h3n2_2deme"/>
<log idref="popSizes.t:h3n2_2deme"/>
<log idref="rateMatrix.t:h3n2_2deme"/>
```

Then, in the third `<logger>` element (which has `id="treelog.t:h3n2_2deme"`),
replace `<log idref="Tree.t:h3n2_2deme"/>` with `<log
idref="structuredCoalescent.t:h3n2_2deme"/>`.

Finally, delete the last two `<logger>` elements which have attributes
`id="maptreelog.t:h3n2_2deme"` and `id="typednodetreelog.t:h3n2_2deme"`. Note that each of
these loggers span 3 lines - you should therefore have deleted 6 lines in this
step.

## Updating the parameter priors

As we will see shortly, BASTA and MultiTypeTree differ slightly in
their definition of their subpopulation size parameter - for the same data, BASTA produces population sizes which are a factor of two larger than those produced by MultiTypeTree.  This is of no real consequence provided one knows which definition is being used. However, it means that we must take care when applying the priors defined over MultiTypeTree population sizes to those in BASTA.

In our case, we have used a very tight uniform prior of [0.1, 3] on the
population size. The equivalent prior applied to a BASTA analysis is [0.2, 6].
To change this, find the `<prior>` element with the attribute
`id="popSizesPrior.t:h3n2_2deme"`:

```xml
<prior id="popSizesPrior.t:h3n2_2deme" name="distribution" x="@popSizes.t:h3n2_2deme">
    <Uniform id="Uniform.0" lower="0.1" name="distr" upper="3.0"/>
</prior>
```

replace `lower="0.1"` with `lower="0.2"` and `upper="3.0"` with `upper="6.0"`.

## Reducing the chain length

BASTA seems to require more time per iteration than MultiTypeTree, but BASTA in
general requires fewer iterations to produce the same ESS values.  Our final
step is therefore to reduce the number of steps in the MCMC chain.  To do this,
locate the first line of the `<run>` element, which should be somewhere near
the begining of the file and look like the following:

```xml
<run id="mcmc" spec="MCMC" chainLength="3000000">
```

We can see here the default value of 3 million iterations that we used in the
previous tutorial. Change this value to 1 million.

# Running the analysis

Once you've finished updating the XML, you can run it in exactly the same way
as you would run any other BEAST 2 XML.

The 1 million steps we have chosen to run require on the order of 6 minutes to
complete on a modern computer.

**If for some reason you have trouble running BEAST on the computer you are
using for the tutorial or if anything else goes wrong, you can
[[download the final log files|h3n2_2deme_BASTA_logs.zip]] and use them to complete the
tutorial.**

## Debugging errors

Be warned that you are very likely to have BEAST exit with an error the first
time you run your new XML. This is because BEAST, like most software that uses text
files as input, expects its syntax rules to be strictly obeyed.  During the
course of editing the XML, it's highly likely that at least one minor error has
crept in. Therefore, if (when!) this error occurs, pay close attention to what
the error says - it will give you some hints as to what the error is and where
to look in the file for the error.

For example, consider the following BEAST output (for brevity, only the final
few lines are printed):

```
File: h3n2_BASTA.xml seed: 1452739825706 threads: 1
Loading package bacter v1.0.0-pre6
Loading package BEASTLabs v1.3.0
Loading package BASTA v2.1.0
Loading package MODEL-SELECTION v1.1.0
Loading package MASTER v4.1.3
Loading package MultiTypeTree v5.4.0
Loading package SNAPP v1.2.5
Loading package EpiInf v1.0.0
Loading package BDSKY v1.2.2
Loading package BEAST_CLASSIC v1.2.0
[Fatal Error] h3n2_BASTA.xml:469:14: The value of attribute "spec" associated with an element type "log" must not contain the '<' character.
org.xml.sax.SAXParseException; systemId: file:/home/tvaughan/.beast/2.3/MultiTypeTree/examples/tmp/h3n2_2deme_BASTA.xml; lineNumber: 469; columnNumber: 14; The value of attribute "spec" associated with an element type "log" must not contain the '<' character.
        at com.sun.org.apache.xerces.internal.parsers.DOMParser.parse(DOMParser.java:257)
        at com.sun.org.apache.xerces.internal.jaxp.DocumentBuilderImpl.parse(DocumentBuilderImpl.java:339)
        at javax.xml.parsers.DocumentBuilder.parse(DocumentBuilder.java:205)
        at beast.util.XMLParser.parseFile(Unknown Source)
        at beast.app.BeastMCMC.parseArgs(Unknown Source)
        at beast.app.beastapp.BeastMain.main(Unknown Source)
        at beast.app.beastapp.BeastLauncher.main(Unknown Source)
```

The line starting with `[Fatal Error]` is the first sign that something has
gone wrong.  The next line starts with `org.xml.sax.SAXParseException`. This
indicates that this is an XML parsing error: the problem is that our file does
not follow standard XML rules for some reason. This line also indicates that
the problem first became obvious on line 469, column 14. The complaint is that
the parser did not expect to see the character `<` at this point. Why not?
Looking again at the error, it seems to be suggesting that this `<` is
appearing in the value of a `spec` attribute. How could this be? Looking closely in the file at the line immediately above (468) we see:
```xml
<log id="treeLength.t:h3n2_2deme" spec='multitypetree.util.TreeLengthLogger" tree="@Tree.t:h3n2_2deme"/>

```
The syntax highlighting gives a strong clue as to the error: everything,
including keywords, to the right of the opening quote for the `spec` attribute
is coloured blue.  This is because the value of the spec attribute starts with
a single quote character `'` but is incorrectly terminated by a double quote
`"`.  XML requires an attribute value to be terminated by the same kind of
quote that it starts with, so the parser continues to treat the rest of that
line and the next as part of the value of `spec` - hence the error.

Another example might be the following output (again truncated for brevity):

```
Error 122 parsing the xml input file

Cannot create class: multitypetre.util.TreeLengthLogger. Class could not be found. Did you mean snap.TreeLengthLogger?

Error detected about here:
  <beast>
      <run id='mcmc' spec='MCMC'>
          <logger id='tracelog'>
              <log id='treeLength.t:h3n2_2deme' spec='multitypetre.util.TreeLengthLogger'>

```

Here BEAST is complaining that it doesn't recognise a name specified in the
XML, specifically `multitypetre.util.TreeLengthLogger`. Helpfully it tries to
guess what you might have meant: `snap.TreeLengthLogger`.  However, in this
case the guess is way off.  Again, the trick is to look very carefully at the
error. By doing this we see that we've typed `multitypetre` instead of
`multitypetree` - the missing 'e' is the culprit!

Of course the errors you see will be different, but hopefully these examples
have given you some idea as to how these can be solved.

# Analyzing the results

Like the MultiTypeTree analysis, the results of the BASTA analysis consist of:

1. The parameter log, written to the file `h3n2_2deme_BASTA.log`, and
2. The tree log, which is written to `h3n2_2deme_BASTA.h3n2.trees`.

Unlike the MultiTypeTree analysis, no `.map.trees` or `.typedNode.trees` files are produced.

One thing to keep in mind is that BASTA does not use the original deme labels
in the output, but instead uses integers corresponding to the position in the
alphabetically/lexographically ordered list of these labels. In our case the
(sorted) original labels were HongKong and NewZealand, so the mapping will
be 1 -> HongKong and 2 -> NewZealand.

## Parameter log file analysis

We again use [Tracer](http://tree.bio.ed.ac.uk/software/tracer/) to view the
parameter log file in exactly the same manner as for the MultiTypeTree
tutorial. You will probably see that some of the ESS values are still quite
low. As for the previous MultiTypeTree analysis, a serious analysis of this
data would require maybe four times as many iterations as this to ensure that
ESS values for all parameters exceed the accesptability threshold of 200.

Now, consider the marginal posteriors of the three sub-population sizes.
Note that the population sizes are refered to as popSizes.t:h3n2_2deme1,
and popSizes.t:h3n2_2deme2 - the final integer representing the
index into the alphabetically ordered list of deme names.  Hence the first is
HongKong (black distribution), the second is NewZealand (blue distribution).

[[images_tutorial_BASTA/tracer_subpops.png]]

These distributions look very similar to the marginal densities we saw from the
MultiTypeTree analysis.  Close inspection reveals however that the BASTA
population sizes are greater by a factor of 2 than the MultiTypeTree sizes, as
we anticipated.  This is no cause for concern, but simply due to BASTA and
MultiTypeTree using definitions of the population size parameter that differ by
this factor.  What is important is that once this factor is taken into account,
the two sets of distributions should overlap nicely.

Determining whether this is true is not possible in Tracer due to the different
order and number of elements that appear in the MultiTypeTree and BASTA log
files. Instead, we will do this in R.

Open R and ensure the working directory is set to a directory containing both
the MultiTypeTree and BASTA log files from this tutorial and the last. Then,
load the contents of the parameter log files as data frames using the following

    > df <- read.table("h3n2_2deme.log", header=TRUE, sep='\t')
    > dfb <- read.table("h3n2_2deme_BASTA.log", header=TRUE, sep='\t')

The first thing we need to do is remove a fraction of these logs to account for
MCMC burn-in. The easiest way to do this is to define a function:

    > removeBurnin <- function(df, burninFrac=0.1) {
        n <- dim(df)[1]
        return(df[-(1:ceiling(n*burninFrac)),])
    }

Use this function to strip 10% (or some other amount) from the head of the logs
to allow for the burn-in period. (Use Tracer to determine whether or not this is
a sensible choice.)

    > df <- removeBurnin(df, burninFrac=0.1)
    > dfb <- removeBurnin(dfb, burninFrac=0.1)

Then use the following commands to produce a figure comparing the marginal densities:

    > plot(density(df$migModel.t.h3n2_2deme.popSize_HongKong), xlim=c(0,3), ylim=c(0,3),
         lwd=2, col='black',
         xlab="Population size", main="BASTA/MultiTypeTree H3N2 pop size comparison")
    > lines(density(df$migModel.t.h3n2_2deme.popSize_NewZealand),
          col='blue', lwd=2)
    > lines(density(dfb$popSizes.t.h3n2_2deme1/2), xlim=c(0,3), ylim=c(0,5),
          col='black', lty=2, lwd=2)
    > lines(density(dfb$popSizes.t.h3n2_2deme2/2), col='blue',
          lty=2, lwd=2)
    > legend('topright', inset=0.05,
        c("HongKong", "NewZealand", "MultiTypeTree", "BASTA"),
        lty=c(1,1,1,2), lwd=2, col=c("black", "blue", "grey", "grey"))

Note that we have divided the population sizes reported by BASTA by 2 for the
purposes of comparison.  This should produce a figure similar to the following:

[[images_tutorial_BASTA/popSize_compare.png]]

Thus we confirm that the population sizes inferred by BASTA are in agreement
with those inferred by the MultiTypeTree analysis.

## Tree file analysis

The tree log file produced by BASTA is named `h3n2_2deme_BASTA.h3n2_2deme.trees`.
The raw trees it contains can easily be viewed using
[IcyTree](http://tgvaughan.github.io/icytree), colouring the tree edges by "location":

[[images_tutorial_BASTA/tree_posterior_sample.png]]

Notice that while the edges are annotated with their locations, there are no
location changes appearing along edges. Since BASTA integrates over the
migration histories internally, the tree log file `h3n2_2deme_BASTA.h3n2_2deme.trees`
produced by the analysis is similar to the `h3n2.h3n2.typedNode.log` file
produced by the MultiTypeTree analysis, in that it only contains information
regarding the location of lineages at the internal coalescent nodes.  This
means that we can analyze this file directly using TreeAnnotator to produce a
summary tree.

To do this, open TreeAnnotator again and select `h3n2_2deme_BASTA.h3n2_2deme.trees` as the
input file and choose `h3n2_2deme_BASTA.summary.tree` as the output file. Also set
the burn-in fraction to 10% and select "Mean heights" from the drop-down menu
to the right of "Node heights".  Then press Run.

[[images_tutorial_BASTA/treeannotator.png]]

Again open [IcyTree](http://tgvaughan.github.io/icytree) (in Google Chrome or
Mozilla Firefox), open the File menu and select "Load from file". Then choose
the summary tree using the file selector dialog. This will display the summary
tree in black and white. Now adjust the following style options:

1. To show the locations as edge colours, open the Style
menu and select "Colour edges by" and choose "location" from the menu that
appears.

2. To display the axis and the legend, select Style->"Display axis" and Style->"Display legend".

3. Choose Style->"Edge opacity"->location.prob. to make edges with a low
posterior for their location to appear increasingly transparent.

4. Finally, choose Style->"Node height error bars" and choose `height_95%_HPD`.

(Remember,
many of these options have keyboard shortcuts that can be found by selecting
"Keyboard shortcuts..." from the Help menu or by simply pressing '?'.)

Once these options are set, you should see something like this:

[[images_tutorial_BASTA/summary_tree.png]]

Comparing this with the summary figure from the MultiTypeTree tutorial again
suggest that BASTA's results are very close - indeed almost indistinguishable
in this case - from those of the exact structed coalescent.

# Final thoughts

While this tutorial has explained in detail how to use BASTA as a package, it
has not demonstrated the real strength of BASTA which lies in annalyzing data
involving many more than 2 locations.  I encourage you to read the BASTA paper
in full and perhaps now progress onto looking at its own documentation to get a
deeper understanding of what it is capable of.
