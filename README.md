# Open OnDemand Batch Connect &mdash; RStudio Server

A Batch Connect app for the ACC's [Open OnDemand](https://www.openondemand.org/) instance that launches [RStudio Server](https://posit.co/products/open-source/rstudio-server/) rootless inside an [Apptainer](https://apptainer.org/) container within a Slurm batch job on the ACC HPC cluster.

Container images are pulled from the [Rocker Project versioned stack](https://rocker-project.org/images/) into `/mnt/containers/images/rstudio/`:

- `rstudio-4.6.2.sif` (`rocker/rstudio:4.6.2`) &mdash; base RStudio Server
- `tidyverse-4.6.2.sif` (`rocker/tidyverse:4.6.2`) &mdash; adds tidyverse &amp; `devtools`
- `verse-4.6.2.sif` (`rocker/verse:4.6.2`) &mdash; adds TeX Live &amp; publishing packages
- `geospatial-4.6.2.sif` (`rocker/geospatial:4.6.2`) &mdash; adds geospatial packages (GDAL, GEOS, PROJ, `sf`, `terra`, …)
- `ml-latest.sif` (`rocker/ml:latest`) &mdash; CUDA + tidyverse + Python/`reticulate` for GPU/ML workloads

## Form fields

| Field | Default | Meaning |
|---|---|---|
| RStudio image | `rocker/rstudio (R 4.6.2)` | Apptainer `.sif` image under `/mnt/containers/images/rstudio/` |
| Account | &mdash; | Slurm resource account ID |
| Partition | &mdash; | Slurm partition (e.g. `cpu-wide`, or `gpu` for GPUs) |
| Cores | `1` | CPU cores for the session (`sbatch --nodes=1 --ntasks=1 --cpus-per-task=...`), 1–256 |
| Memory | `16G` | Memory for the job (`sbatch --mem`), Slurm units (`4G`, `32G`, `1T`, …) |
| GPUs | `0` | GPUs to allocate (`sbatch --gres=gpu:N`), 0–2; select partition `gpu` (`hpc-nodegpu01`, up to 2× NVIDIA H100 80 GB) |
| Hours | `1` | Wall time (the `gpu` partition allows up to 8 h) |

## Adding more RStudio images

Pull additional Rocker images into `/mnt/containers/images/rstudio/` and add entries to `r_image.options` in `form.yml`.

## Session behaviour

- RStudio's runtime state (`/var/run/rstudio-server`) and SQLite database (`/var/lib/rstudio-server`) are placed on node-local scratch (`$TMPDIR` / `/tmp`) to avoid NFS file-locking issues on `/mnt`.
- `/mnt` is bind-mounted into the container; user-installed R packages persist in your home directory under `~/R/` (versioned by R release).
- `SLURM_CPUS_PER_TASK` and `OMP_NUM_THREADS` are forwarded into the container so R respects the allocated CPU core count.
- Authentication uses a per-job generated one-time password verified by `template/bin/auth` via `--auth-pam-helper-path`.
- When GPUs are requested (`gpus > 0`), Apptainer is invoked with `--nv`.
