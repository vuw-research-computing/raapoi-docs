
## Using Containers
Researchers can use containers (similar to those created/managed via Docker) within the cluster.  This is a great way to run difficult-to-compile applications or to share workflows among colleagues.

See also: [Apptainer (previously Singularity)](../examples/Apptainer-Singularity.md)

!!! Note
    Singularity has been retired on Rāpoi: older Singularity modules have been removed, and `Singularity/3.10.2` now displays a retirement message asking users to use Apptainer instead. Apptainer is installed system-wide (i.e. no need to load a module), and in most cases you only need to substitute `singularity` with `apptainer` when running existing scripts or commands. Please **do not** run `apptainer` on the login node—always use an interactive compute session (e.g. via `srun` on `quicktest`) or a batch job (`sbatch`).

### Running an interactive container

Users can run within a container interactively, this is great for testing code before running a job.  Here is an example of running an instance of the docker container lolcow:

```
srun --pty -c 4 --mem=64G bash
apptainer pull docker://godlovedc/lolcow
apptainer shell lolcow_latest.sif
```

Once you have typed the _apptainer shell_ command you will be within the container and can type the commands available from within the container such as the lolcow utilities **fortune | cowsay | lolcat**

### Running a container in batch

Running a batch job with containers is similar to running a regular job, but will ultimately depend on how the container was created, so your mileage may vary.  Here is an example batch submit script that will run the _autometa_ software that was created in a docker image, lets name the submit file runContainer.sh:
```
#SBATCH -J autometa-job
#SBATCH -c 4
#SBATCH --mem=64G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=myemail@email.net
#SBATCH --time=12:00:00

apptainer pull docker://jasonkwan/autometa:latest
apptainer exec autometa_latest.sif calculate_read_coverage.py somedata.dat
```

Now to run the job (assuming you have the .py and .dat files) you do the usual:
```
sbatch runContainer.sh
```

Note that _apptainer shell_ is primarily for interactive use and _apptainer exec_ (or possibly _apptainer run_) are for executing scripts/workflows via the applications that were built into the container. It is important to know how the container was created to make effective use of the software.
