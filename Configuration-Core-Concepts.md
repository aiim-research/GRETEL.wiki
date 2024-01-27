![Classes Involved in Dataset generation](https://raw.githubusercontent.com/aiim-research/GRETEL/main/examples/img/diagram/Configuration.svg)
<p align="center" ><strong>Figure 1:</strong>A high-level overview of a configuration.</p>

A Configuration is a JSON/JSONC file that defines the main components GRETEL must use, as depicted in the figure above.
The components that must be used are declared through the following mandatory sections:
* [experiment] (#experiment-section)
* [do-pairs] (#do-pairs-section)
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


```json
"do-pairs": [{
        "dataset" : {
            "class": "src.dataset.dataset_base.Dataset",
            "parameters": {
                "generator": {
                    "class": "src.dataset.generators.treecycles_rand.TreeCyclesRand", 
                    "parameters": { "num_instances": 128, "num_nodes_per_instance": 32, "ratio_nodes_in_cycles": 0.2}
                }
            } 
        },
        "oracle": {
            "class": "src.oracle.nn.torch.OracleTorch",
            "parameters": {
                "epochs": 200,
                "batch_size": 32,
                "optimizer": {
                    "class": "torch.optim.RMSprop",
                    "parameters": {
                        "lr":0.01                
                    }
                  },
                "loss_fn": {
                    "class": "torch.nn.CrossEntropyLoss",
                    "parameters": {     
                      "reduction": "mean"
                    }
                  },
                "model": { 
                  "class": "src.oracle.nn.gcn.DownstreamGCN",
                  "parameters": {"num_conv_layers":3,"num_dense_layers":1,"conv_booster":2,"linear_decay":1.8}
              } 
            }   
        }
    }],
```

## explainers section

## evaluation_metrics section
This section contains the list of the metrics that will be used at evaluation time. It is worth noticing, as previously stated that this part of GRETEL is inherited from V1 and has not been updated yet. For this reason, it is not aligned with the current configuration philosophy, and the keywords, such as the *"runtime"* one, are fixed.

Here is the full list of the currently implemented metrics as reported in the snippet available at [config/snippets/default_metrics.json](https://github.com/aiim-research/GRETEL/blob/main/config/snippets/default_metrics.json):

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
This section contains the declarations of the paths that will be used by the framework. The declared names, such as *dataset_store_path*,  are fixed, but their values can be customized. Note that those paths are mainly the store paths the cache mechanism uses since each imported dataset can declare its own source folder. It is worth noticing that *log_store_path* will be produced the logs of the runtime (stdout), and in *output_store_path* will be stored the results of the evaluation (might be important to take notes of this folder for the analysts of the results). It follows the default snippet also available [config/snippets/default_store_paths.json](https://github.com/aiim-research/GRETEL/blob/main/config/snippets/default_store_paths.json):

```json
 "store_paths": [
        {"name": "dataset_store_path", "address": "./data/cache/datasets/"},        
        {"name": "oracle_store_path", "address": "./data/cache/oracles/"},
        {"name": "embedder_store_path", "address": "./data/cache/oracles/"},
        {"name": "explainer_store_path", "address": "./data/cache/explainers/"},        
        {"name": "log_store_path", "address": "./output/logs/"},
        {"name": "output_store_path", "address": "./output/results/"}
    ]
```

## Relationships among Sections
As is possible to notice, almost all the sections define a list of objects. Thus, hereafter, we discuss the fundamental relationships that exist among them.