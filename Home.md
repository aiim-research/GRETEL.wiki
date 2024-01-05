# First steps with GRETEL
## Prepare the environment
We suggest proceeding to create a (CONDA) environment in the following way (referring also to the script launchers/env_install.sh):
```console
conda update -n base -c defaults conda -y
conda create -n GRTL python=3.9 -y
```

Activate the created env:
```console
conda activate GRTL
```

Install with pip Pytorch at first and then the other dependencies (Metal(MPS) support is not yet tested; CUDA support is tested but not widely; thus, CPU support remains the safest choice.):

```console
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu

pip install picologging==0.9.2 exmol gensim joblib jsonpickle karateclub matplotlib networkx numpy pandas rdkit scikit-learn scipy selfies sqlalchemy black typing-extensions torch_geometric dgl IPython ipykernel flufl.lock jsonc-parser

```

## How to run an experiment
The initialization mechanism in GRETEL 2.0 was completely refactored.
A slightly different logic comes in place with a more robust and flexible mechanism.

Thus, new configuration files are needed. Even if they are not yet final, you can take a look at the folder config.

To run a configuration (configure the environment upfront):
```console
python main.py <CONFIG_FILE>
```
