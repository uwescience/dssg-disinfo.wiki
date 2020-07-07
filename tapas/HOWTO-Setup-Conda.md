# How to setup conda


################################################################################
## Getting Started

Conda is already installed on this machine (tapas). To use conda with your
account, you need to run the command `conda init` once--this will put some code
in your `~/.bashrc` file that starts conda when you login.

The default conda environment is "base". However, on tapas, base is an
environment managed by the system, so you cannot install packages into it. To
install your own packages, you will need to create your own environment. To
create an environment named "dssg" that uses python 3.7, you would use the
following commands:

```
conda create --name dssg python=3.7
```

To activate the environment, you would use:

```
conda activate dssg
```

To ensure that this environment is automatically activated when conda starts up,
you can add the above line to your .bashrc file:

```
echo "conda activate dssg" >> ~/.bashrc
```


################################################################################
## Exposing a Conda environment to Jupyterhub

If you have made a local conda environment such as the dssg environment above,
you can install it into the Jupyterhub environment list via the following
commands:

```
conda install ipykernel
python -m ipykernel install --user --name=dssg
```

Once you've done this (and logged out and back into your jupyterhub sessions),
you will be able to change your notebook's kernel to the "dssg" kernel, or to
launch a notebook with a dssg kernel from the launcher.

