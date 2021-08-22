- **Error message "Exception: Action type cannot be macro_action in Round 2"**  
The macro_action cannot be used in the "Hard" environment (see options.yml file to either change control type or environment version)

- **Error message "Exception: Baseline autoconfig only supports macro_action and joints control"**  
The baseline has been tested only with macro_action and joints control.
If you want to try the baseline with cartesian control, you have to edit baseline/config.yml file and turn the autoconfig option to off to stop this error. Other changes might also be needed to ensure that the baseline works under cartesian control (untested).
