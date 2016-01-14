Nicola De Maio and colleagues have developed and implemented an an extremely
useful approximation to the full coalescent and implemented it as a BEAST 2
package named BASTA. The approximation allows BASTA to avoid sampling
individual migration histories, which can dramatically speed up the analysis -
particularly large numbers of demes are involved.  This tutorial outlines a
procedure for modifying the XML file for a MultiTypeTree analysis generated
using BEAUti so that the BASTA package is used instead.

**WARNING: This is a short tutorial that follows on from the
[[Beginner's Tutorial|Beginner's-Tutorial]].  This tutorial uses files
generated during the course of the previous one, so it is absolutely essential
that you complete the Beginner's Tutorial first.**

# Installing BASTA

As for MultiTypeTree, installation of BASTA is accomplished via BEAUti's
package manager.  Simply start BEAUti, select File->"Manage packages", find and
select BASTA in the table, then click Install/Update.

[[images_tutorial2/install_basta.png]]
