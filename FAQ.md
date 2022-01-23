- **Error message "FileNotFoundError: [Errno 2] No such file or directory: 'transitions_file.npz'"**  
    This means that the baseline is configured to look for a file called "transitions_file.npz" but it could not find it.  
    This file contains the experience gathered during the intrinsic phase.  
    To avoid the error, you have to run the intrinsic phase first - the baseline will automatically save a transitions_file.npz at the end of the intrinsic phase.  

- **Error message "Exception: Action type cannot be macro_action in Round 2"**  
    The macro_action cannot be used in the "Hard" environment (see options.yml file to either change control type or environment version)

- **Error message "Exception: Baseline autoconfig only supports macro_action and joints control"**  
    The baseline has been tested only with macro_action and joints control.
    If you want to try the baseline with cartesian control, you have to edit baseline/config.yml file and turn the autoconfig option to off to stop this error. Other changes might also be needed to ensure that the baseline works under cartesian control (untested).

- **Error message during environment creation: make not found**  
    Some of the python packages are built during installation, so they need make and other programs to be compiled.  
    On Ubuntu, it is possible to install these programs by doing:
    ```
    sudo apt-get install build-essential
    ```
    If the environment creation was interrupted by this error (or other errors), you may need to either install the remaining packages one by one or simply remove the environment altogheter and recreate it from scratch by doing:
    ```
    conda remove --name real_robots --all
    conda env create -f environment.yml
    ```
