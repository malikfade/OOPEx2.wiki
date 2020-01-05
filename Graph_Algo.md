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
