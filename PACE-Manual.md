The the Partnership for an Advanced Computing Environment (**PACE**) provides GT faculty participants a sustainable leading-edge high performance computing (HPC) infrastructure with technical support services.

There are two main computing clusters on PACE: **Phoenix** and **Hive**. Currently, our group only has access to the Phoenix cluster.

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

The ssh client will prompt you to enter your GT `password`.

Currently, PACE does **not** offer password-less login options.

# Acquiring Computing Resources
Once you established a connection to PACE/Phoenix, you will be assigned to one of the login nodes. You **should not** be running computationally expensive tasks or jobs on the login node. This sometimes includes creating a new `conda` environment. To gain dedicated resources, see below.

## Interactive
### GPU
To acquire an interactive session with 1 dedicated GPU for 4 hours, do

```
qsub -l walltime=04:00:00 -l nodes=1:ppn=8:gpus=1:exclusive_process -l pmem=2gb -q inferno -I -A xxxxxx
```

> For our group, `-A xxxxxx` should be `-A GT-vfung3`.

### CPU
To acquire an interactive session for 4 hours, do

```
qsub -l walltime=04:00:00 -l nodes=2:ppn=4 -l pmem=1gb -q inferno -I -A xxxxxx
```

> For our group, `-A xxxxxx` should be `-A GT-vfung3`.

### On-demand Apps: Jupyter Notebook
Phoenix also provides on-demand applications online, such as **Jupyter**, **MATLAB** and **RStudio**. To use these applications, visit [Open OnDemand](https://ondemand-phoenix.pace.gatech.edu/).

## Job Submission
While an interactive session is useful in debugging your code and setting up environments, it is advised to submit computationally intensive jobs that will take longer than 30mins through the scheduler. We do so through a **PBS** script.

<div align="center">
<img src="https://docs.pace.gatech.edu/img/clusterFlow.jpg">