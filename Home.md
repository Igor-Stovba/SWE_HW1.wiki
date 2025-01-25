# Documentation of implemented algorithms
## Dijkstra's algorithm
[Description](https://neerc.ifmo.ru/wiki/index.php?title=%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%94%D0%B5%D0%B9%D0%BA%D1%81%D1%82%D1%80%D1%8B)

There are 2 implementations of Dijsktra algorithm: low-, high-density. The weights SHOULD be non-negative.
When the common structure of graph is rather well defined and clear, it is suitable to choose the correct mode.

Both algorithms accept *start* vertex (`int`), *end* vertex (`int`) and the graph in form of the adjacency list.
It returns the pair of values: weight of the shortest path and the path itself.

## The Bellman-Ford algorithm
[Description](https://neerc.ifmo.ru/wiki/index.php?title=%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%A4%D0%BE%D1%80%D0%B4%D0%B0-%D0%91%D0%B5%D0%BB%D0%BB%D0%BC%D0%B0%D0%BD%D0%B0)

It solves the same problem as Dijkstra except that the weights can be negative, BUT there shouldn't be negative cycles.

The algorithm accepts *start* vertex (`int`) and the graph in form of the adjacency list.
It returns the vector of shortest paths from *start* to all vertexes of the graph.

## Johnson's algorithm
[Description](https://neerc.ifmo.ru/wiki/index.php?title=%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%94%D0%B6%D0%BE%D0%BD%D1%81%D0%BE%D0%BD%D0%B0)

It makes sense to use this algorithm only if you have negative weights (without negative cycles) and at the same time you
should perform multiple queries. Then the algorithm calculates the Johnson's potentials and returns them.

In turn, the user can add these potentials to the initial graph and then invoke more efficient Dijkstra algorithms as much as needed.

## search algorithm A*
[Description](https://neerc.ifmo.ru/wiki/index.php?title=%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_A*)

A* is a modified version of Dijkstra's algorithm, which can be more efficient for computing path to a one specific vertice. It needs heuristic function that estimates distance between two vertices and gives higher priority to the ones closer to target vertice.

## The Floyd Warshall algorithm
[Description](https://neerc.ifmo.ru/wiki/index.php?title=%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%A4%D0%BB%D0%BE%D0%B9%D0%B4%D0%B0)

The Floyd Warshall algorithm computes distance from all to all and the paths can also be restored.


## Lee's algorithm (wave algorithm)
[Description](https://ru.wikipedia.org/wiki/%D0%90%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC_%D0%9B%D0%B8)

Lee's algorithm is actually just a version of bfs that explicitly stores "levels" of search and can only be used with unweighted graphs. Typically used for searching paths on a game map. Our implementation works for rectangular mazes defined by boolean arrays. You can also print the found path using print_maze_path.

# Architectural documentation
## Main components

1) Converter - the class whose task is to convert between one graph's representation to another one.
 Supported representations:
 * // TODO
 * 
2) Graph algorithms

## Testing
### Functional testing
//TODO

### Benchmark testing
`Google Benchmark` and `Boost Graph Library` are used to do benchmark testing. 