### Check if Anaconda is installed 
`which conda`  // for Linux
`conda --version` // for all OS

### Updating conda
`conda update conda`

### Managing environments
Listing environments
`conda info --envs`

Creating environment
`conda create --name <environment_name> [packages_to_install] [python=3.6]`

Activating environment
`conda activate <environment_name>`  // for WinOs
`conda source activate <environment_name>` // for Linux

