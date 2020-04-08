# Conda Environment
This explains how to create the conda environment and install the basic libraries.

1. `ssh -C -D 10000 <username>@satori-login-001.mit.edu`
2. `conda create -n <environment name> python=<python version>`
3. `conda activate <environment name>`
4. `conda install powerai=<powerai version>` The version 1.6.2 is proved to be stable. It comes with Tensorflow 1.15.
5. Interactive jobs: `bsub -W 3:00 -q normal -gpu "num=2" -R "select[type==any]" -Is bash`

# Jupyter Lab

This shows how to set up Jupyter Lab on IBM Satori cluster.

Open the Firefox (or any other browsers you do not use):
1. Go to Preferences and search for `Proxy` to open `Connection Settings`
2. Select "Manual proxy configuration", type `localhost` in SOCKS Host, and put `10000` in Port.

In terminal:
1. `ssh -C -D 10000 <username>@satori-login-001.mit.edu`
2. `conda activate <environment name>`
3. `conda install jupyterlab`
4. `python -m ipykernel install --user --name <environment name>`
5. Interactive jobs: `bsub -W 3:00 -q normal -gpu "num=2" -R "select[type==any]" -Is bash`
6. `conda activate <environment name>`
7. `jupyter lab --ip 0.0.0.0 --no-browser`
8. Copy and paste the URL to Firefox and replace `node00xx` with `172.30.100.xx` Make sure both "xx"s are the same.