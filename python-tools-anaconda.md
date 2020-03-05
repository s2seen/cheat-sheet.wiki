### Check if Anaconda is installed 

`which conda`  // for Linux

`conda --version` // general check for all OS

### Updating Anaconda

`conda update conda`

### Managing environments

Listing all environments

`conda info --envs`

Creating an environment

`conda create --name <environment_name> [packages_to_install] [python=3.6]`

Activating an environment

`conda activate <environment_name>`  // for WinOs

`conda source activate <environment_name>` // for Linux

Deactivating an enviroment / Going back to base environment

`conda activate`    // for Win

`conda source activate`    // for Linux

### Managing packages

Listing packages installed into current environment

`conda list [package]`

Searching for a package into Anaconda repository

`conda search <package>`

Installing a package into current environment

`conda install <package>`

