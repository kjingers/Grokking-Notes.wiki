This is how we can implement this algorithm:

a. Initialization

1. We will store the graph in Adjacency Lists, which means each parent vertex will have a list containing all of its children. We will do this using a HashMap where the ‘key’ will be the parent vertex number and the value will be a List containing children vertices.

2. To find the sources, we will keep a HashMap to count the in-degrees i.e., count of incoming edges of each vertex. Any vertex with ‘0’ in-degree will be a source.

b. Build the graph and find in-degrees of all vertices

1. We will build the graph from the input and populate the in-degrees HashMap.

c. Find all sources

1. All vertices with ‘0’ in-degrees will be our sources and we will store them in a Queue.

d. Sort

1. For each source, do the following things:
* Add it to the sorted list.
* Get all of its children from the graph.
* Decrement the in-degree of each child by 1.
* If a child’s in-degree becomes ‘0’, add it to the sources Queue.
2. Repeat step 1, until the source Queue is empty.

# Topological Sort
```
from collections import deque

def topological_sort(vertices, edges):
  sortedOrder = []
  sources = deque()
  graph = {}
  inDegrees = {}
  
  # If the number of vertices is 0, return empty list
  if vertices <= 0:
    return sortedOrder


  # Initialize Adjacency List and Indegrees Hashmap
  graph = {i: [] for i in range(vertices)}
  inDegrees = {i: 0 for i in range(vertices)}

  # Build the graph and Indegrees Hashmap
  for parent, child in edges:
    graph[parent].append(child)
    inDegrees[child] += 1

  # Add sources to source queue
  for vertex in inDegrees:
    if inDegrees[vertex] == 0:
      sources.append(vertex)

  # While source queue, pop source. 
  # - Add to sourtedOrder list
  # - Decrement indegrees map
  # - If 0 indegrees, add to sources queue
  while sources:
    source = sources.popleft()
    sortedOrder.append(source)
    for child in graph[source]:
      inDegrees[child] -= 1
      if inDegrees[child] == 0:
        sources.append(child)

  return sortedOrder


def main():
  print("Topological sort: " +
        str(topological_sort(4, [[3, 2], [3, 0], [2, 0], [2, 1]])))
  print("Topological sort: " +
        str(topological_sort(5, [[4, 2], [4, 3], [2, 0], [2, 1], [3, 1]])))
  print("Topological sort: " +
        str(topological_sort(7, [[6, 4], [6, 2], [5, 3], [5, 4], [3, 0], [3, 1], [3, 2], [4, 1]])))


main()

```
# Task Scheduling (COurse Schedule)
```
from collections import deque


def is_scheduling_possible(tasks, prerequisites):
      sortedOrder = []
      sources = deque()
      graph = {i: [] for i in range(tasks)}
      inDegrees = {i: 0 for i in range(tasks)}

      # Build Graph and inDegrees
      for parent, child in prerequisites:
            graph[parent].append(child)
            inDegrees[child] += 1
      
      # Add all sources to queue
      for vertex, numInDegrees in inDegrees.items():
            if numInDegrees == 0:
                  sources.append(vertex)

      # While sources: pop source, add to sorted order
      # Decrement inDegrees. Add to sources if 0 inDegrees
      while sources:
            source = sources.popleft()
            sortedOrder.append(source)
            for vertex in graph[source]:
                  inDegrees[vertex] -= 1
                  if inDegrees[vertex] == 0:
                        sources.append(vertex)
      
      
      return tasks == len(sortedOrder)
  


def main():
  print("Is scheduling possible: " +
        str(is_scheduling_possible(3, [[0, 1], [1, 2]])))
  print("Is scheduling possible: " +
        str(is_scheduling_possible(3, [[0, 1], [1, 2], [2, 0]])))
  print("Is scheduling possible: " +
        str(is_scheduling_possible(6, [[0, 4], [1, 4], [3, 2], [1, 3]])))

main()

```