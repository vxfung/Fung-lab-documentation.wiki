# Table of Contents
1. [Moving `.conda` to Project Space](#moving-conda-to-project-space)
2. [Creating Command-line Shortcuts](#creating-command-line-shortcuts)
3. [Remote Development Through VS Code](#remote-development-through-vs-code)

# Moving `.conda` to Project Space
On a computing cluster, every account is assigned a **home** directory. On [NERSC](https://github.com/vxfung/Fung-lab-documentation/wiki/NERSC-Manual), the home directory is capped at 40GB while it is 10GB on [PACE](). This becomes a problem when you have a handful of conda environments and they take up more space than your home directory has.

## What is `.conda`
> `.conda` is a folder resides in your root directory, you can view it by doing `ls -l -a ~/`

On some computing systems, the installation location of conda is not always writable to the current user. This happens most often on centralized computing clusters (such as NERSC and PACE) shared by many users. Yet, when creating a new conda environment, anaconda always requires one user-writable location to store package cache and directory information for that particular environment. When the installation location is not accessible, anaconda will write to `.conda` folder instead.

## Create Symbolic Link for `.conda`
Since the project directory usually has a lot more free space, we can move the `.conda` folder to the project space and create a [symbolic link](https://en.wikipedia.org/wiki/Symbolic_link) for it in our root directory. This is equivalent to moving large conda environments to the project space.

### Example on NERSC
On NERSC, our project directory is `/global/cfs/projectdirs/m3641/`. If you have not done so yet, create a folder in it using your name.

1. If a `.conda` directory exists in your home directory, you can move it to your folder in the project directory by doing `mv ~/.conda /global/cfs/projectdirs/m3641/YOURNAME/.`. If there is no `.conda` directory, you can create one in the project directory by doing `mkdir /global/cfs/projectdirs/m3641/YOURNAME/.conda`.
2. Create a symbolic link to the `.conda` directory in the project space by `ln -s /global/cfs/projectdirs/m3641/YOURNAME/.conda ~/.conda`.

If you do `ls -l -a ~/`, you will see the following:
```
lrwxrwxrwx    1 username username     43 Oct 11 15:26 .conda -> /global/cfs/projectdirs/m3641/YOURNAME/.conda/
```
The arrow `->` shows that our `.conda` is actually pointing to the location in the project space.

# Creating Command-line Shortcuts

## Functions
We can make life a lot easier with command-line shortcuts. For instance, to gain an interactive computing session on NERSC, we would need to type in the following:

```
salloc --nodes 1 --qos interactive --time 04:00:00 --constraint gpu --gpus 4 --account=m3641_g
```

We can save this as a **bash** function to `~/.bashrc`. 

> Note that both NERSC and PACE uses bash shell and thus we will need to make modification to `~/.bashrc`. It is best to first check which shell an operating system is using by doing `echo $SHELL`.

To edit `~/.bashrc`, we can open it by
- `vim ~/.bashrc` on NERSC (check out this [vim cheatsheet](https://vim.rtorr.com/)), 
- `nano ~/.bashrc` on PACE (check out this [nano cheatsheet](https://www.nano-editor.org/dist/latest/cheatsheet.html)),
- Remote development using VS Code for both NERSC and PACE.

At the bottom of `~/.bashrc`, we can add

```
four_gpus(){
salloc --nodes 1 --qos interactive --time 04:00:00 --constraint gpu --gpus 4 --account=m3641_g
}
```

Here, `four_gpus` is the name of the bash function we created. After saving and closing `~/.bashrc`, we need to reload it by

```
source ~/.bashrc
```

This is because `.bashrc` is run only once after the shell starts (which means that you don't have to do this command in your next login).

Now, if your type `four_gpus` and press Enter, you will see that you are requesting for an interactive session.

## Aliases
Aliases are another powerful supplement to the current commands. An alias can be created by adding the following line to your `~/.bashrc`:

```
alias l='ls -l -a'
```

This means that we are creating a new command `l` which is equivalent to the command `ls -l -a`.

Since we often need to access certain paths in our project space, we can add the following to `~/.bashrc`:

```
alias datasets="cd /path/to/dataset/folder/"
```

# Remote Development Through VS Code
You can do remote development through the VS Code Remote Development Extension Pack.

## Pre-requisite
1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Install the VS Code [Remote Development Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
3. Set up `~/.ssh/config`

To set up `~/.ssh/config`, simply open the file using any editor and add a remote server to the bottom of the file according to the following format:

```
Host <server-name>
  User <username>
  Hostname <url or ip address>
  IdentityFile <path to ssh key for passwordless connection>
```

The following is an example based on NERSC Perlmutter:

```
Host pmutter
  User <your-username>
  Hostname perlmutter-p1.nersc.gov
  IdentityFile ~/.ssh/nersc
```

Since PACE does not support password-less connection, we can simply remove the `IdentityFile` line.

## Using Remove Development
Once the Remove Development extension pack is installed, access the VS code **command palette** by doing

- `Shift + Command + P` on Mac
- `Shift + Ctrl + P` on Windows/Linux

In the command palette, search for `Remote-SSH: Connect to Host...`. Press `Enter` and you will see a list of available servers as indicated in your `~/.ssh/config` file.

Choose the server you wish to connect. If password-less connection is not enabled, VS code will prompt you to enter your password. You can click on the File Explorer on the sidebar menu to open a directory or project (password is prompted one more time).