* This class represents the "regular" Graph Theory algorithms.
* @authors MalikFaris and FadeAamir.

**Graph_Algo's Variables:**
* DGraph gr.

**Constructors:**
1. Graph_Algo().
2. Graph_Algo(DGraph g).


**Functions:**

1. init(graph g) - Init this set of algorithms on the parameter.

2. copy() - Copies the graph.

3. init(String file_name) - Init a graph from file.

4. save(String file_name) - Saves the graph to a file.

5. isConnected() - Returns true if and only if there is a valid path from EVERY node to each other node.

6. double shortestPathDist(int src, int dest) - Return the length of the shortest path between src to dest.

7. List<node_data> shortestPath(int src, int dest) - Return the shortest path between src to dest - as an ordered List of nodes.

8. List<node_data> TSP(List targets) - Computes and return a relatively short path which visits each node in the targets List.
9. copy - Deep copy.

10. Youmyneighbour - Checks if two nodes are connected.

11. istherepath - used to check if there is a path between 2 nodes.

12. shuffle- based on java's shuffle method.

13. alltargetvisited- checks if all target nodes have been visited.

14. infinity- Method that check if there are nodes that weight infinity.

15. UnvisitedMin- Creates a list of unvisited nodes.

16. dijakstra-
* The famous dijakstra algorithm for calculating the paths from a selected node.
* to all other nodes in graph.
* for further reading Visit this site:
https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

17. Reverse-reverse graph's edges,  for each edge, replace dest with source.

18. DFS-
The famous DFS algorithm:
* used for traversing a graph.
* for further reading visit this site:
* https://en.wikipedia.org/wiki/Depth-first_search


