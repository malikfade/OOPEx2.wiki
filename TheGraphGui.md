* This class makes a Gui window to represent a graph and use the Algorithms from class Graph_Algo on it.
* Use the methods and represent it on the Gui.
* @authors MalikFaris and FadiAamir.



**TheGraphGui's variables:**
* graph gr - is the graph we draw - might change during the program.
* graph original - is the original graph we init when starting the program(cannot be changed).


**TheGraphGui's Functions:**

1. Init Original Graph - to init back the graph we started the program with.

2. Init from File - to init a new graph from file.

3. Save as File - to save the current graph to a file.

4. Save as PNG - to save an image of our current graph.

5. Draw new-Added Nodes - to repaint the graph and add new-added nodes or edges to the gui.

6. IsConnected - send a little Gui window to tell you if the graph is connected or not.

7. Shortest path Distance - send a little Gui window to ask you for nodes to check the distance between, then Print it.

8. Show Shortest Path - send a little Gui window to ask for nodes, then compute the shortest path, and draw it.

9. The Salesman Problem - send a little Gui window to ask for the nodes you want to visit, then draw a path accordingly.

10. copy - Deep copy.

11. Youmyneighbour - Checks if two nodes are connected.

12. istherepath - used to check if there is a path between 2 nodes.

13. shuffle- based on java's shuffle method.

14. alltargetvisited- checks if all target nodes have been visited.

15. infinity- Method that check if there are nodes that weight infinity.

16. UunvisitedMin- Creates a list of unvisited nodes.

17. dijakstra-
* The famous dijakstra algorithm for calculating the paths from a selected node.
* to all other nodes in graph.
* for further reading Visit this site:
https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

18. Reverse-reverse graph's edges,  for each edge, replace dest with source.

19. DFS-
The famous DFS algorithm:
* used for traversing a graph.
* for further reading visit this site:
* https://en.wikipedia.org/wiki/Depth-first_search



