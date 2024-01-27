![Classes Involved in Dataset generation](https://raw.githubusercontent.com/aiim-research/GRETEL/main/examples/img/diagram/Configuration.svg)
<p align="center" ><strong>Figure 1:</strong>A high-level overview of a configuration.</p>

A Configuration is a JSON/JSONC file that defines the main components GRETEL must use, as depicted in the figure above.
The components that must be used are declared through the following mandatory sections:
* experiment
* do-pairs
* explainers
* evaluation_metrics
* store_paths

Note that sections reported above must be considered reserved keywords at the root level of the configuration; on the other hand, they can be reordered as per your preference.
