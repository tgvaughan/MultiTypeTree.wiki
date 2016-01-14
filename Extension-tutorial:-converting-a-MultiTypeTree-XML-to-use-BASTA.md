# Introduction 

Nicola De Maio and colleagues have developed and implemented an an extremely
useful approximation to the full coalescent and implemented it as a BEAST 2
package named BASTA. (Read
[the paper](http://dx.doi.org/10.1371/journal.pgen.1005421)
and visit the
[web page](https://bitbucket.org/nicofmay/basta-bayesian-structured-coalescent-approximation).)
The approximation allows BASTA to avoid sampling
individual migration histories, which can dramatically speed up the analysis -
particularly large numbers of demes are involved.  This tutorial outlines a
procedure for modifying the XML file for a MultiTypeTree analysis generated
using BEAUti so that the BASTA package is used instead.

**WARNING: This is a short tutorial that follows on from the
[[Beginner's Tutorial|Beginner's-Tutorial]].  This tutorial uses files
generated during the course of the previous one, so it is absolutely essential
that you complete the Beginner's Tutorial first.**

## Software Requirements

This tutorial has exactly the same software requirements as the [[Beginner's Tutorial|Beginner's-Tutorial]].

## Installing BASTA

As for MultiTypeTree, installation of BASTA is accomplished via BEAUti's
package manager.  Simply start BEAUti, then select File->"Manage Packages". Now
find and select BASTA in the table, then click Install/Upgrade:

[[images_tutorial2/install_basta.png]]

# Modifying the XML

As part of the last tutorial, you generated a BEAST 2 XML file named
`h3n2.xml`. Create a copy of this file named `h3n2_BASTA.xml` and open it using
your favourite text editor. All subsequent edits will be done to this file.

**WARNING:** Microsoft Word is _not_ a text editor in the sense that I mean
here. Instead, I am referring to software that edits and writes plain ASCII or
Unicode text.  Unless you're running something very interesting indeed, you
will almost certainly have such a program already installed on your system
(e.g. Notepad under Windows, nano or vi under GNU/Linux, the plain text mode of
TextEdit under OS X), but by googling [text editor](https://www.google.co.nz/search?q=text+editor) you should be easily
able to find something for your system that includes slightly fancier features
but hugely useful such as syntax highlighting and automatic indenting.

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
<stateNode id="Tree.t:h3n2" spec="beast.evolution.tree.StructuredCoalescentMultiTypeTree">
    <migrationModel id="migModelInit.t:h3n2" spec="beast.evolution.tree.MigrationModel">
        <parameter id="RealParameter.0" dimension="6" estimate="false" name="rateMatrix">1.0 1.0 1.0 1.0 1.0 1.0</parameter>
        <parameter id="RealParameter.01" dimension="3" estimate="false" name="popSizes">1.0 1.0 1.0</parameter>
    </migrationModel>
    ...
```

The first changes we need to make are to replace
`StructuredCaolescentMultiTypeTree` with
`StructuredCoalescentMultiTypeTreeVolz` on the first line and on the remaining
lines to replace all ocurrences of `migrationModel` and `MigrationModel` with
`migrationModelVolz` and `MigrationModelVolz`, respectively.

## Updating the tree prior

Next, search the XML file for "structuredCoalescent".  That should take you to
the following `<distribution>` element which defines the approximate structured
coalescent tree prior:

```xml
<distribution id="structuredCoalescent.t:h3n2" spec="multitypetree.distributions.StructuredCoalescentTreeDensity" multiTypeTree="@Tree.t:h3n2">
    <migrationModel id="migModel.t:h3n2" spec="beast.evolution.tree.MigrationModel" popSizes="@popSizes.t:h3n2" rateMatrix="@rateMatrix.t:h3n2"/>
</distribution>
```

In the first line, change
`multitypetree.distributions.StructuredCoalescentTreeDensity` to
`multitypetreeVolz.distributions.StructuredCoalescentTreeDensityVolz` and the
attribute name `multiTypeTree` to `multiTypeTreeVolz`.

In the second line, change the tag name `migrationModel` to
`migrationModelVolz` and replace `beast.evolution.tree.MigrationModel` with
`beast.evolution.tree.MigrationModelVolz`.

## Updating the operators

Further on in the file, you should find a list of `<operator>` elements.
Delete all of these from the first (with the attribute `id="STX.t:h3n2`) to the
end of the element with the attribute `id="MTTUpDown.t:h3n2`, inclusive.

In place of these operators, add the following lines:

```xml
<operator spec='TypedSubtreeExchangeVolz' id='STX' weight="10" multiTypeTree="@Tree.t:h3n2" migrationModel="@migModel.t:h3n2"/>
<operator spec="TypedWilsonBaldingVolz" id="TWB" weight="10" multiTypeTree="@Tree.t:h3n2" migrationModel="@migModel.t:h3n2" alpha="0.2"/>
<operator spec="MultiTypeUniformVolz" id="MTU" weight="10" multiTypeTree="@Tree.t:h3n2" includeRoot="true" rootScaleFactor="0.9"/>
<operator spec="MultiTypeTreeScaleVolz" id="MTTS2" weight="10" multiTypeTree="@Tree.t:h3n2" scaleFactor="0.98" useOldTreeScaler="true"/>
```

## Updating the loggers

# Analyzing the results
