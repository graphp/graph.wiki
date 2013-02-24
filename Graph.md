The class names correspond to the underlying mathematical concepts, so it helps if you're familiar with [graph theory](http://en.wikipedia.org/wiki/Graph_theory).

Simply put, the `Graph` is what you're most likely going to care about. It provides methods for accessing and manipulating vertices  (plural of `Vertex`) and `Edges`, as well as statistical information and quick access to common algorithms.

It extends the `Set` and merely uses it as the underlying data structure to keep track of any number of vertices and edges.

# Methods

TODO: list available graph methods

## Aliases

The following list of methods is provided as a reference for
methods that are _NOT_ available for the reasons given below.
It provides hints as to why they're not available and where
to look for instead.

### isEmpty()
(not well-defined)
* see Graph::getNumberOfEdges()
* see Graph::getNumberOfVertices()

### getSize()
(not well defined)
* see Graph::getNumberOfEdges()

### count()
(not well defined)
* see Graph::getNumberOfEdges()

### hasHamiltonianPath()
* see Hamiltonian::hasPath()

### hasHamiltonianCycle()
* see Hamiltonian::hasCycle()

### isTraceable()
* see Hamiltonian::hasPath()

### hasEulerianCycle()
(duplicate)
* see Graph::isEulerian()

### hasEulerianPath()
* see Eulerian::hasPath()

### isTraversable()
* see Eulerian::hasPath()

### isCyclic()
(duplicate)
* see Graph::hasCycle()

### isAcyclic()
(negative duplicate)
* see Graph::hasCycle()

### isDag()
"directed acyclic graph"
* see Graph::isDirected() && !Graph::hasCycle()

### isFinite()
(useless)
useless as library can only handle finite graphs

### isInfinite()
(useless negative of isFinite())

### isMultigraph()
(duplicate)
* see Graph::hasEdgeParallel