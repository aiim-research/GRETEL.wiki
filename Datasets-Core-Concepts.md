![Classes Involved in Dataset generation](https://raw.githubusercontent.com/aiim-research/GRETEL/main/examples/img/diagram/Dataset.svg)
<p align="center" ><strong>Figure 1:</strong> Overview of the classes involved in the datasets creation and management.</p>

# DataInstance
*DataInstance* represents the base class for further extension. A DataInstance object contains an id, the data payload, a label, and a reference to the dataset that olds this object.
## GraphInstance
*GraphInstance* extends the DataInstance class by adding also *node_features*,*edge_features*,*edge_weights*, and *graph_features*. All those data must be passed at initialization time.
* 

# Dataset

# Generator

# Manipulator