This page gives an overview about the `Walk` class, bundling the following mathematical concepts: walk, path, cycle, circuit, loop, trail, tour, etc.

# Methods

TODO: list all methods

## Aliases

The following list of methods is provided as a reference for
methods that are _NOT_ available for the reasons given below.
It provides hints as to why they're not available and where
to look for instead.

### isClosed()
(duplicate)
* see Walk::isCycle()

### isOpen()
(negative duplicate)
* negate Walk::isCycle()

### getLength()
(duplicate)
* see Walk::getNumberOfEdges()

### getSize()
(duplicate)
* see Walk::getNumberOfEdges()

### isChain()
(duplicate)
* see Walk::isSimple()

### isTrail()
(duplicate)
* see Walk::isPath()

### isTour()
(not well-defined)
"closed trail"
* see Walk::isCycle() && Walk::isPath()

### isCircuit()
(not well-defined)
"closed trail"
* see Walk::isCycle() && Walk::isPath()

### isSpanning()
(duplicate)
* see isHamiltonian()