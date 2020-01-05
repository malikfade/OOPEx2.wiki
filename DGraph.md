* This interface represents a directional weighted graph.
* @authors MalikFaris and FadiAamir.

**DGraph variables:** 
1. HashMap <Integer , HashMap <Integer , edge_data>> --> Obtaining all the edges in the graph saving them.
2. HashMap <Integer , node_data> ---> Obtaining all the nodes in the graph saving them.
3. int MC --> Demonstrates  the amount of changes that has been applied.
4. edgesCounter -- > The amount of edges we have in the graph.


**Constructors:**
1. DGraph().
2. DGraph(DGraph G).


**Functions:**


1.getNode(int key) -return the node with the given key.

2.getEdge(int src, int dest) -return the edge that has the given src and dest.

3.addNode(node_data n) - add the given node to my nodeMap.

4.connect(int src, int dest, double w) - create new edge from the given src-node to the given dest-node with the given weight. 

5.getV() - return the nodes in the graph.

6.getE(int node_id) - return  all the neighbor edges.

7.removeNode(int key) -Remove the node with the given key and all the edges related.

8.removeEdge(int src, int dest) - remove the edge with the given src and dest.

9.nodeSize() - return the amount of nodes in the graph.

10.edgeSize() - return the amount of edges in the graph.

11.getMC() - return the MC.












 


