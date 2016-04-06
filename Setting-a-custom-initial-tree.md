Generally speaking, the initial state of an MCMC chain should not influence the results of the analysis - provided the chain has converged to the target density.  That said, there are at least two instances where specifying the starting state for the tree might be useful:

1. The target density function is zero for large areas of the state space, meaning that randomly chosen trees are often  invalid, or
2. The tree has been inferred as the result of some other analysis and is to be assumed known.

As its name suggests, MultiTypeTree (MTT) deals with "typed" trees.  MTT provides two classes for specifying starting trees: MultiTypeTreeFromNewick which initializes a typed tree from its _typed_ newick representation, and MultiTypeTreeFromUntypedNewick which initializes the typed tree by taking an _untyped_ newick representation and augmenting this with simulated type changes.

To perform either of these initializations, first set up an analysis using BEAUti in the way described by the tutorials listed [[here|Home]] and open up the resulting XML file using your favourite text editor. Then locate the `<stateNode>` element that initialises the tree. (BEAUti makes this the first element of the `<state>`. By default a structured coalescent simulation is used to initialize the tree:

```xml
<run id="mcmc" spec="MCMC" chainLength="10000000">
    <state id="state" storeEvery="5000">
        <stateNode id="Tree.t:h3n2" spec="beast.evolution.tree.StructuredCoalescentMultiTypeTree">
            <migrationModel --- />
            <typeTrait --- />
            <trait --- />
```