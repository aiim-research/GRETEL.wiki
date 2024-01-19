# First steps with GRETEL
## Quick start with the docker image
The easiest way to get Gretel up and running with all the dependencies is to pull the development Docker image available in [Docker Hub](https://hub.docker.com/):

```
docker pull gretelxai/gretel:latest
```

The image is based on `tensorflow/tensorflow:latest-gpu` and it's GPU ready. In order to setup the container we recommend you to run:

```
docker-compose run gretel
```

* pytorch/pytorch:2.1.0-cuda11.8-cudnn8-devel

For simplicity we provide several **makefile** rules for easy interaction with the Docker interface:

 * `make docker` - builds the development image from scratch
 * `make pull` - pull the development image
 * `make push` - push the development image
 * `make demo` - run the demo in the development image.


## Prepare Local the environment
We suggest proceeding to create a (CONDA) environment in the following way (referring also to the script launchers/env_install.sh):
```console
conda update -n base -c defaults conda -y
conda create -n GRTL python=3.9 -y
```

Activate the created env:
```console
conda activate GRTL
```

Install with pip Pytorch at first and then the other dependencies (MPS support is not yet tested; CUDA support is tested but not widely; thus, CPU support remains the safest choice):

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
