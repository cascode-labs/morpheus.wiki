To start working with Morpheus follow the instructions below.
Clone the repository:
```console
git clone https://github.com/cascode-labs/morpheus.git
```

[Install mambaforge](https://github.com/conda-forge/miniforge#mambaforge)

Build and activate the environment with the following commands:

```console
mamba env create -f environment.yml
conda activate morpheus
```
To build the executable run the following command:
```console
bash build.sh
```
Now the executable should be in the dist folder of the project