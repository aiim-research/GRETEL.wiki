![Classes Involved in Dataset generation](https://raw.githubusercontent.com/aiim-research/GRETEL/main/examples/img/diagram/Configuration.svg)
<p align="center" ><strong>Figure 1:</strong>A high-level overview of a configuration.</p>

A Configuration is a JSON/JSONC file that defines the main components GRETEL must use, as depicted in the figure above.
The components that must be used are declared through the following mandatory sections:
* [experiment](#experiment-section)
* [do-pairs](#do-pairs-section)
* [explainers] (#explainers-section)
* [evaluation_metrics] (#evaluation_metrics-section)
* [store_paths] (#store_paths-section)

Note that sections reported above must be considered reserved keywords at the root level of the configuration; on the other hand, they can be reordered as per your preference. 

Hereafter, a sketch of the configuration is reported for having a broad picture. Note that objects/nested-json-nodes are denoted by ```json { ... }``` for readability.

```json
{  
    "experiment" : {
        "scope": "examples_configs",
        "parameters" : {}
    },
    "do-pairs": [
        {"dataset" : { ... }, "oracle": { ... }},
        .
        .
        {"dataset" : { ... }, "oracle": { ... }},
    ],
    "explainers": [
        { ... },
        .
        .
        { ... } 
    ],
    "evaluation_metrics": [ 
        { ... },
        .
        .
        { ... }  
    ],
    "store_paths": [ 
        { ... },
        .
        .
        { ... } 
    ]
}
```
Note also that the logic of the **evaluation_metrics and store_paths** sections are still the same as the previous version of GRETEL (1) and, for this reason, they are slightly inconsistent (in terms of naming and initialization mechanism) with the current logic of GRETEL 2.

## experiment section

## do-pairs section

## explainers section

## evaluation_metrics section
This section contains just a list of metrics that will be used at evaluation time. It is worth noticing, as previously stated, that this part of GRETEL is inherited from V1 and has not been updated yet; for this reason, it is not aligned with the current configuration philosophy.

Here is the full list of the currently implemented metrics as reported in the snippet available in the [config/snippets](https://raw.githubusercontent.com/aiim-research/GRETEL/main/config/snippets/default_metrics.json) folder:

```json
 {"evaluation_metrics": [ 
    {"name": "runtime", "parameters": {}},
    {"name": "graph_edit_distance", "parameters": {}},
    {"name": "oracle_calls", "parameters": {}},
    {"name": "correctness", "parameters": {}},
    {"name": "sparsity", "parameters": {}},
    {"name": "fidelity", "parameters": {}},
    {"name": "oracle_accuracy", "parameters": {}}
 ]}
```


## store_paths section




## Relationships among Sections
As is possible to notice, almost all the sections define a list of objects. Thus, hereafter, we discuss the fundamental relationships that exist among them.