## NodeData:
- Node class **:** It holds the values of the Node and Edges from this node to other nodes or other nodes to this node, and key for unique ID and his location.


## DiGraph
###### the class import GraphInterface that represents an interface of a graph.

- v_size: Returns the number of vertices in this graph.
- e_size: Returns the number of edges in this graph.
- get_all_v: return a dictionary of all the nodes in the Graph, each node is represented using a pair (node_id, node_data)
- all_in_edges_of_node: return a dictionary of all the nodes connected to (into) node_id , each node is represented using a pair (other_node_id, weight)
- all_out_edges_of_node: return a dictionary of all the nodes connected from node_id , each node is represented using a pair (other_node_id, weight)
- get_mc: The current version of this graph.
- add_edge: Adds an new edge to the graph.
- add_node: Adds a new node to the graph.
- remove_node: Remove a specific node from the graph.
- remove_edge: Remove an specific edge from the graph.

## GraphAlgo
 #### This is the graphClass that all the algorithms would operate in.

We create a graph from the previous class, and on that we will run the algorithm.
- get_graph: returns the graph that we preforms the algorithms on.
- load_from_json: Loads a graph from a json string.
- load_from_json_file: Loads a graph from a json file.
- save_to_json: Saves the graph in JSON format to a file.
- shortest_path: finds the shortest path between two nodes that the function receive and returns the distance and a list of the path itself.
- TSP: Finds the shortest path that visits all the nodes in the list of our Graph.
- centerPoint: Finds the node that has the shortest distance to it's farthest node.
- plot_graph: Plots the graph. If the nodes have a position the nodes will be placed there.
  Otherwise, they will be placed in a random spot.
