![Classes Involved in Dataset generation](https://raw.githubusercontent.com/aiim-research/GRETEL/main/examples/img/diagram/Dataset.svg)
<p align="center" ><strong>Figure 1:</strong> Overview of the classes involved in the datasets creation and management.</p>

# DataInstance
*DataInstance* represents the base class for further extension. A DataInstance object contains an id, the data payload, a label, and a reference to the dataset that olds this object.
## GraphInstance
*GraphInstance* extends the DataInstance class by adding also *node_features*, *edge_features*, *edge_weights*, and *graph_features*. All those data must be passed at initialization time.
* *data* is an $n \times n$ matrix (i.e., it is the binary adjacency matrix);
* *node_features* is an $n \times d$ matrix where $d$ is the number of node features;
* *edge_features* is an $e \times f$ matrix where $e$ is the number of edges and $f$ is the number of edge features;
* *edge_weights* is an $n \times n$ matrix containing the weight of each edge (i.e., it is the weighted adjacency matrix);
* *graph_features* is a vector of size $1 \times g$ that contains the *"global"* attribute of the graph. E.g., the *diameter*.

**Notes:**
* ***The number of the features must be constant even if they are not used by all the nodes/edges/graphs.***
* ***The node_features,edge_feater, and graph_feature maps must be initialised once for all the instances at Dataset level.***

# Dataset

# Generator

# Manipulator