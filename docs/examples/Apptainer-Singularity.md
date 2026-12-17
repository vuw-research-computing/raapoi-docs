## Apptainer (previously Singularity)

While there are many modules on Rāpoi, sometimes you might want to install your own packages in your own way.  Apptainer (previously Singularity) allows you to do this.  If you are familiar with Docker, Apptainer is similar, except you can't get/use root (or sudo) once your container is running on Rāpoi.  However, you *can* have sudo rights locally on your own machine, setup your container however you like, then run it without sudo on the cluster.

!!! Note
    Singularity has been retired on Rāpoi: older Singularity modules have been removed, and `Singularity/3.10.2` now displays a retirement message asking users to use Apptainer instead. Apptainer is installed system-wide (i.e. no need to load a module), and in most cases you only need to substitute `singularity` with `apptainer` when running existing scripts or commands. Please **do not** run `apptainer` on the login node—always use an interactive compute session (e.g. via `srun` on `quicktest`) or a batch job (`sbatch`).

See also: [Using containers](../advanced/containers.md)

### Pulling an existing image and launching a container

There are a wide range of pre-built images available via container registries such as Docker Hub, Quay.io, Google Artifact Registry (previously Google Container Registry), etc.

Pulling and launching a pre-built image is generally straightforward. Here we briefly describe the steps to run an Ubuntu image.

First set yourself up in an interactive session on the quicktest node, changing the resource requirements as desired:
```
srun --partition=quicktest --ntasks=1 --mem=4GB --time=1:00:00 --pty bash
```

Now pull an apptainer image:
```
apptainer pull docker://ubuntu:22.04
```
This will have created a file `ubuntu_22.04.sif` in your current directory.

Now run a container from the image:
```
apptainer run ubuntu_22.04.sif
```
You will now be within a bash shell within the ubuntu container. This is a minimal instance of the ubuntu operating system, so there won't be much you can do, but these two steps are more or less the same for any pre-built image you might find on a container registry. 

Note that Apptainer is currently set to automatically mount your `$HOME` and `$PWD` directories within the container (along with a few other locations), which you can verify with the command `ls` while inside the container. Other directories can also be mounted within the container, as needed, by adding the argument `--bind /directory/on/raapoi:/directory/in/container` when launching a container.


### Building an image locally and launching it on Rāpoi

Apptainer allows you to use most (but not all!) docker images on Rāpoi.

On your local machine create the container definition file

input_args_example.def
```bash
BootStrap: docker
From: ubuntu:22.04

%runscript
    exec echo "$@"

%labels
    Author JaneDoe
```

This will build an Ubuntu 22.04 container (from the Docker registry) that will eventually run on Rāpoi (which runs Rocky Linux).  This container has a runscript which just echoes back any arguments sent to the container when you start it up.

Build the container *locally* with sudo and apptainer (this requires you to have installed apptainer locally, see [https://apptainer.org/docs/admin/main/installation.html](https://apptainer.org/docs/admin/main/installation.html))
```bash
apptainer build inputexample.sif input_args_example.def 
```
If you are building on a machine with an arm-based cpu, you'll need to add the argument `--arch amd64` to ensure the container is built with an architecture appropriate for running on Rāpoi.

!!! Note
    The following alternative for remote building of singularity containers is no longer an option.
    
    Using [Sylabs Remote Builder](https://www.sylabs.io/docs/) is another option to build containers remotely. A Sylabs account and access token are required to use this feature. To build the container remotely, use the following command:
    ```bash
    singularity build --remote inputexample.sif input_args_example.def
    ```

This will build an image that you can't modify any further and is immediately suitable to run on Rāpoi
Copy this file to Rāpoi via sftp
```bash
scp inputexample.sif <username>@raapoi.vuw.ac.nz:
```
If desired, add a path (relative to your Rāpoi home directory) after the colon.

Now log into Rāpoi and create a submit script using Apptainer on the cluster

apptainer_submit.sh
```bash
#!/bin/bash

#SBATCH --job-name=apptainer_test
#SBATCH -o apptainer_test.out
#SBATCH -e apptainer_test.err
#SBATCH --time=00:00:20
#SBATCH --ntasks=1
#SBATCH --mem=1G

apptainer run inputexample.sif "hello from a container"
```

Submit the script to the slurm queue with the usual
```bash
sbatch apptainer_submit.sh
```

The container image built in this example was very simple, and didn't require installing any additional software into the ubuntu operating system. It is beyond the scope of these docs to go into all the details of container building. Docker has various resources that can help you learn about this process [https://docs.docker.com/learn/paths/build-and-share-your-own-images/](https://docs.docker.com/learn/paths/build-and-share-your-own-images/).

### Apptainer/TensorFlow Example

tensor.def
```bash
Bootstrap: docker
From: tensorflow/tensorflow:latest

%post
apt-get update && apt-get -y install wget build-essential 

%runscript
    exec python "$@"

```

compile this *locally* with sudo and Apptainer.
```bash
apptainer build tensorflow.sif tensor.def 
```

Create a quick tensorflow test code
tensortest.py
```python
import tensorflow as tf
mnist = tf.keras.datasets.mnist

(x_train, y_train),(x_test, y_test) = mnist.load_data()
x_train, x_test = x_train / 255.0, x_test / 255.0

model = tf.keras.models.Sequential([
  tf.keras.layers.Flatten(input_shape=(28, 28)),
  tf.keras.layers.Dense(512, activation=tf.nn.relu),
  tf.keras.layers.Dropout(0.2),
  tf.keras.layers.Dense(10, activation=tf.nn.softmax)
])
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

model.fit(x_train, y_train, epochs=5)
model.evaluate(x_test, y_test)
```

Copy your tensorflow image and and code files to Rāpoi via sftp (or whatever you prefer)
```bash
sftp <username>@raapoi.vuw.ac.nz
cd <where you want to work>
put *   #put all files in your local directory onto Rāpoi
```

Let's quickly test the code via an interactive session on a compute node.
```bash
srun --partition=quicktest --ntasks=1 --mem=4G --time=00:30:00 --pty bash

# Now on the compute node - note you might need to wait if nodes are busy
apptainer shell tensorflow.sif 

# Now in the container
python3 tensortest.py 

exit # exit the container
exit # exit the interactive session on the node
```

Create a submit script using Apptainer on the cluster

tensorflow_submit.sh
```bash
#!/bin/bash

#SBATCH --job-name=tensorflow_test
#SBATCH -o tensorflow_test.out
#SBATCH -e tensorflow_test.err
#SBATCH --time=00:10:00
#SBATCH --partition=parallel
#SBATCH --ntasks=1
#SBATCH --mem=4G

# Run the python script container via the runscript defined in the image
apptainer run tensorflow.sif tensortest.py 
```

Submit the script to the slurm queue with:
```bash
sbatch tensorflow_submit.sh
```

### Apptainer/MaxBin2 Example
In a sensible location, either in your home directory or on scratch, start an interactive compute session on `quicktest` (do not pull or run containers on the login node):

```bash
srun --partition=quicktest --ntasks=1 --mem=4G --time=00:30:00 --pty bash
```

Get the maxbin2 container, there are a few places to get this, but we will get the bioconda container as it is more recent than the one referenced on the official maxbin site.

```bash
apptainer pull docker://quay.io/biocontainers/maxbin2:2.2.6--h14c3975_0
mv maxbin2_2.2.6--h14c3975_0.sif maxbin2_2.2.6.sif #rename for convenience
```

Download some test data (note: `downloads.jbei.org` may no longer resolve; if it is unavailable, you can substitute your own scaffold/abundance files or extract the test dataset from a MaxBin2 archive on [SourceForge](https://sourceforge.net/projects/maxbin2/files/)):

```bash
mkdir rawdata
curl -fL "https://downloads.jbei.org/data/microbial_communities/MaxBin/getfile.php?20x.scaffold" -o rawdata/20x.scaffold
curl -fL "https://downloads.jbei.org/data/microbial_communities/MaxBin/getfile.php?20x.abund" -o rawdata/20x.abund
```

Create an output data location and exit the interactive session
```bash
mkdir output
exit
```

Create a submit script using Apptainer on the cluster

maxbin2_submit.sh
```bash
#!/bin/bash

#SBATCH --job-name=maxbin2_test
#SBATCH -o maxbin2_test.out
#SBATCH -e maxbin2_test.err
#SBATCH --time=00:10:00
#SBATCH --partition=parallel
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=4G

apptainer exec maxbin2_2.2.6.sif run_MaxBin.pl -contig rawdata/20x.scaffold -abund rawdata/20x.abund -out output/20x.out -thread 4 
```

Submit the job with:
```bash
sbatch maxbin2_submit.sh
```

### Sandbox Container Example

This lets you have root inside a container *locally* and make changes to it.  This is really handy for determining how to setup your container.  While you can convert the sandbox container to one you can run on Rāpoi, I suggest you *don't do this*. Use the sandbox to figure out how you need to configure your container, what packages to install, config files to change etc. Then create a `.def` file that contains all the necessary steps without the need to use the sandbox - this will make your work more reproducible and easier to share with others.


example.def
```bash
BootStrap: docker
From: ubuntu:22.04

%post
apt-get update && apt-get -y install wget build-essential 

%runscript
    exec echo "$@"

%labels
    Author JaneDoe
    
```

Compile this *locally* with Apptainer.  We are using the `--sandbox` flag to create a writable *container directory* (`example/`) on our local machine using `--fakeroot` (or `sudo` if preferred).
```bash
apptainer build --sandbox --fakeroot example/ example.def
```
Note: if your apptainer installation itself runs via a container, you may need to write the sandbox example into the `/tmp` part of the apptainer container filesystem (i.e. change `example/` to `/tmp/example`).

Now we can run the container we just built, with root privileges inside the container via `--fakeroot`:

```bash
apptainer shell --writable --fakeroot example/
```

Inside the container we now have root and can install packages and modify files in the root directories
```bash
apt update
apt install sqlite3
touch /test.txt  #create an empty file in root
ls /
exit   #exit container
```

To run the container on Rāpoi we convert it to the default immutable `.sif` image with `build` (note: if you used `sudo` instead of `--fakeroot` in the previous steps, you will also need `sudo` here):

```bash
apptainer build --fakeroot new-example.sif example/
```

You could now copy the `new-example.sif` file to Rāpoi and run it there.  However a better workflow is to use this to experiment, to find out what changes you need to make to the image and what packages you need to install.  Once you've done that, I suggest starting afresh and putting *all of the additional software installation steps in the .def file (as part of `%post`)*.  That way when you return to your project in 6 months, or hand it over to someone else, there is a clear record of how the image was built.

### Apptainer/Custom Conda Container - idba example

In this example we'll build an Apptainer container using conda.  The example is building a container for idba - a genome assembler.  Idba is available in bioconda, but not as a biocontainer.  We'll build this container locally to match a local conda environment, then run it on the HPC and do an example assembly.

#### Locally

Make sure you have conda setup on your local machine, anaconda and miniconda are good choices.  Create a new conda environment and install idba

```bash
conda create --name idba
conda install -c bioconda idba
```

Export your conda environment, we will use this to build the container.
```bash
conda env export > environment.yml
```

We will use an Apptainer definition, basing our build on a docker miniconda image.  There is a bunch of stuff in this file to make sure the conda environment is in the path. *[Adapted from stackoverflow](https://stackoverflow.com/questions/54678805/containerize-a-conda-environment-in-a-singularity-container)*

*idba.def*
```
Bootstrap: docker
From: continuumio/miniconda3

%files
    environment.yml

%environment
    PATH=/opt/conda/envs/$(head -1 environment.yml | cut -d' ' -f2)/bin:$PATH

%post
    /opt/conda/bin/conda env create -f environment.yml

%runscript
    exec "$@"
```

Build the image
```bash
apptainer build idba.sif idba.def
```

Now copy `idba.sif` and `environment.yml` (technically the environment file is not needed, but not having it can create a warning) to somewhere sensible on Rāpoi.

#### On Rāpoi

Create a data directory, so we can separate our inputs and outputs.  Download paired-end *E. coli* test reads from the [SPAdes repository](https://github.com/ablab/spades) and decompress them:
```bash
mkdir data
cd data 
wget https://raw.githubusercontent.com/ablab/spades/spades_4.0.0/src/projects/spades/test_dataset/ecoli_1K_1.fq.gz
wget https://raw.githubusercontent.com/ablab/spades/spades_4.0.0/src/projects/spades/test_dataset/ecoli_1K_2.fq.gz
gunzip ecoli_1K_1.fq.gz ecoli_1K_2.fq.gz
cd ..  #back to our project directory
```

The reads we have are paired-end fastq files, but `idba_ud` requires a single interleaved fasta file.  We can use `fq2fa` built into our container to convert them.  Please **do not** run container commands on the Rāpoi login node—start an interactive session on `quicktest` first:

```bash
srun --partition=quicktest --ntasks=1 --mem=2G --time=00:15:00 --pty bash
apptainer exec idba.sif fq2fa --merge --filter data/ecoli_1K_1.fq data/ecoli_1K_2.fq data/read.fa
exit # exit the interactive session
```

Create our sbatch submission script.  Note that this sequence doesn't need a lot of memory, so we'll use 1G. To see your usage after the job has run use ```vuw-job-report <job-id>```

*idba_submit.sh*
```bash
#!/bin/bash

#SBATCH --job-name=idba_test
#SBATCH -o output.out
#SBATCH -e output.err
#SBATCH --time=00:10:00
#SBATCH --partition=quicktest
#SBATCH --ntasks=1
#SBATCH --mem=1G

apptainer exec idba.sif idba_ud -r data/read.fa -o output
```


Now we can submit our script to the queue with
```bash
sbatch idba_submit.sh 
```
