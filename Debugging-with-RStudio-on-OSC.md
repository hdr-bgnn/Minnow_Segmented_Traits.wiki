Before running these steps you should run the workflow once so snakemake will create a conda environment with the dependencies.

Determine where snakemake installed the conda environment for our r dependencies by looking at the first `slurm-<jobid>.out` logs.
```console
module load miniconda3/23.3.1-py310
source activate snakemake
snakemake --list-conda-envs
```
In the output from snakemake you should see an entry with the location for `envs/r-minnows.yaml`.
This is

$ cat slurm-27670242.out | grep r-minnows.yaml
Creating conda environment envs/r-minnows.yaml...
Environment for /users/PAS2136/jbradley/Minnow_Segmented_Traits/workflow/../envs/r-minnows.yaml \
created (location: .snakemake/conda/a207a15a7ade0f18b27e642ab6f62e4d_)
```

So the `.snakemake/conda/a207a15a7ade0f18b27e642ab6f62e4d_` is the 


4.2.1 for R version since this is closest to the version we are using.
