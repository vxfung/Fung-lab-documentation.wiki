The Partnership for an Advanced Computing Environment (**PACE**) provides GT faculty participants a sustainable leading-edge high performance computing (HPC) infrastructure with technical support services.

There are two main computing clusters on PACE: **Phoenix** and **Hive**.

# Table of Contents
1. [Pre-requisite](#pre-requisite)
2. [Login](#login)
3. [Acquiring Computing Resources](#acquiring-computing-resources)
4. [Conda Environment](#conda-environment)

# Pre-requisite
To connect to PACE/Phoenix, you need:

1. Be connected to the GT VPN (for more information, see [this](https://gatech.service-now.com/home/?id=kb_article_view&sysparm_article=KB0026837)).
2. A GT account with valid access to a project with computational/storage resources.

Locally, you need a terminal application. For Linux/MacOS, you can use the default Terminal app. For Windows, you may download [Windows Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701?hl=en-us&gl=us) or [PuTTY](https://www.putty.org/).

# Login
## SSH Connection
The most common way to connect to PACE is via `ssh`, which allows you to establish a secure connection from your local computer (client) to the PACE systems (server). 

Suppose we have an account with username `georgeburdell`. You can connect to **Phoenix** by:

```
ssh georgeburdell@login-phoenix.pace.gatech.edu
```
You can connect to **Hive** by:

```
ssh georgeburdell@login-hive-slurm.pace.gatech.edu
```

The ssh client will prompt you to enter your GT `password`.

## SSH Key Login
To avoid entering your password every time when you need to connect to PACE, you can generate an SSH key pair for authentication. First, in your local computer's terminal, generate the key pair by

```
ssh-keygen
```
You will be prompted with the following line: `Enter file in which to save the key (/Users/georgeburdell/.ssh/id_rsa):`, which is essentially asking you to name your keys (default is `id_rsa`). In our case, key in `pace` and press enter. If prompted to enter passphrase, just skip by pressing enter for now.

When the generation ends, you will find two keys: `pace` and `pace.pub` under the current directory. If the current directory is not `~/.ssh/`, you might want to move these two keys there by `mv pace pace.pub ~/.ssh`. 

Next, we want PACE to host the public key (`pace.pub`). To do this, we can simply do the following:

```
ssh-copy-id -i /path/to/pace.pub georgeburdell@login-phoenix.pace.gatech.edu
```

You will need to key in your password for this action.

Lastly, we just need to edit `~/.ssh/config` accordingly. Below is an example:

```
Host pace
  User georgeburdell
  Hostname login-phoenix.pace.gatech.edu
  IdentityFile /path/to/pace
```

Note that the `IdentityFile` line has to point to the secret key `pace`, the one without `.pub` extension!

Now, make sure to save the changes and in your terminal, do `ssh pace`. No password should be required now.

# Acquiring Computing Resources
Once you established a connection to PACE/Phoenix, you will be assigned to one of the login nodes. You **should not** be running computationally expensive tasks or jobs on the login node. This sometimes includes creating a new `conda` environment. To gain dedicated resources, see below.

## Interactive
### GPU
#### Phoenix
To acquire an interactive session with 1 dedicated GPU for 4 hours, do

```
qsub -l walltime=04:00:00 -l nodes=1:ppn=8:gpus=1:exclusive_process -l pmem=2gb -q inferno -I -A xxxxxx
```

> For our group, `-A xxxxxx` should be `-A GT-vfung3`.

#### Hive
```
salloc -A GT-vfung3 -t 4:00:00 -p hive-gpu-short -N 1 --gres=gpu:1
```

### CPU
To acquire an interactive session for 4 hours, do

```
qsub -l walltime=04:00:00 -l nodes=2:ppn=4 -l pmem=1gb -q inferno -I -A xxxxxx
```

> For our group, `-A xxxxxx` should be `-A GT-vfung3`.

### On-demand Apps: Jupyter Notebook
Phoenix also provides on-demand applications online, such as **Jupyter**, **MATLAB** and **RStudio**. To use these applications, visit [Open OnDemand](https://ondemand-phoenix.pace.gatech.edu/).

## Job Submission
### Phoenix
While an interactive session is useful in debugging your code and setting up environments, it is advised to submit computationally intensive jobs that will take longer than 30mins through the scheduler. We do so through a **PBS** (Portable Bash Script).

The following is an example PBS script named `example.pbs`:

```
#PBS -N example_run                                 # name of job
#PBS -A GT-vfung3                                   # account to which job is charged, ex: GT-gburdell3
#PBS -l nodes=1:ppn=4:gpus=1:exclusive_process      # resources allocated, 1 node 24 processors 1 GPU
#PBS -l pmem=8gb                                    # memory per core
#PBS -l walltime=02:00:00                           # job will run at most 2hrs
#PBS -q inferno                                     # job is submitted to inferno queue
#PBS -j oe                                          # output and error is combined into the same file
#PBS -o example.out                                 # output file is named example.out
#PBS -m abe                                         # sends an email when a) job aborted b) job begins e) job ends
                                                    # computation starts here

module load anaconda3/2021.05
conda activate my_env
cd /directory/to/your/project/
python main.py

```

We can submit the job described in `example.pbs` by doing `qsub example.pbs`. A job ID will be returned and you can check the status of the your job by doing `qstat 4074332` (suppose the job ID is `4074332`). You can also view the status of your jobs on [Open OnDemand](https://ondemand-phoenix.pace.gatech.edu/).

A few things to note about the Phoenix job queue:

1. Try your best to accurately estimate the time needed for your job to complete. The longer the requested duration, the longer it takes for your job to get assigned.
2. Leave a blank line at the end of your PBS script to avoid unknown errors.

For more information, see the official PACE [PBS guide](https://docs.pace.gatech.edu/software/PBS_script_guide/).

### Hive
Example script using slurm, requesting 1 GPU for 1 day
```
#!/bin/bash
#SBATCH --nodes=1
#SBATCH --gres=gpu:1
#SBATCH --time=24:00:00
#SBATCH --account=hive-vfung3
#SBATCH -p hive-gpu

# set up for problem & define any environment variables here
module load anaconda3/2022.05.0.1
conda activate matdeeplearn
python MatDeepLearn_dev/scripts/main.py --run_mode=train --config_path=MatDeepLearn_dev/configs/examples/CGCNN_MP_data.yaml

# perform any cleanup or short post-processing here
```

# Conda Environment
PACE has several anaconda installations available. You can view them with

```
module avail anaconda
```

It is recommended to use the latest installation, e.g. `anaconda3/2021.05`. To load it, do

```
module load anaconda3/2021.05
```

After running the above command, you can use `conda` for installing and managing your Python packages, or creating new conda environments. 

> ❗️ It is strongly recommended to move your `.conda` directory from `root` to the project space as your root directory is only allocated with 10GB of storage. See [General Server Guide](https://github.com/vxfung/Fung-lab-documentation/wiki/General-Server-Guide) or [PACE Conda One-Time Setup](https://docs.pace.gatech.edu/software/anacondaEnv/).