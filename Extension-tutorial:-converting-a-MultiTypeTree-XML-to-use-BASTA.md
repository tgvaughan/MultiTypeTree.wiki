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

## Updating the migration model

Search the XML file for the `<state>` tag.  This begins on a line starting with

```xml
    <state id="state" storeEvery="5000">
```
