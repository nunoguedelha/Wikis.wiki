# Matlab Search Path

## Default Matlab Search Path and User Defined Paths

### Default Search Order

This is the default Matlab path (value returned by the command 'matlapath' in the Matlab command line):

- user defined paths added through 'startup.m'

- value returned by 'userpath'

- environment variable MATLABPATH content

- default paths for Matlab folders (tools and add-ons) and other Mathworks products:

[matlabroot '/toolbox'] folder and sub-folders  
[matlabroot '/examples'] folder and sub-folders  
[userpath '/Add-Ons'] folder and sub-folders  

**Note:**
For instance, in the Matlab command line:  
`>> userpath` returns '/Users/<username>/Documents/MATLAB'  
`>> matlabroot` returns '/Applications/MATLAB_R2017b.app'  

### Full Redefinition of the Matlab Search Path

The search order can be fully redefined in the 'pathdef.m' function, and replace the original default order if Matlab is launched the same location as the 'pathdef.m' function file.

The rules for 'startup.m' are then applicable as before.


### User defined paths in 'startup.m'

The 'startup.m' file is loaded once and the one loaded is the first found, in the following order:
1. local folder from where Matlab is launched,
2. folder defined by 'userpath',
3. folder defined by 'MATLABPATH' variable.

That file contains user defined paths stated as 'addpath <userdefinedpath>' commands. User defined paths defined in the loaded 'startup.m' are always added on top of the Matlab path list. There is no recursivity in the search path processing: a 'startup.m' file will not be searched in the paths defined by a 'startup.m' file loaded earlier.

### MATLABPATH environment variable

You can define the variable directly as follows:
```
>> MATLABPATH=<some-path>
```
on MacOS, or using 'setenv' on Linux.

For this definition to be imported in Matlab, the application has to be run from the same terminal shell where the variable is defined.

For this to work automatically when running Matlab from any newly opened terminal, and from any folder location, set in the `~/.bash_profile`:
```
export MATLABPATH=<some-path>
```

If the application is run from the GUI, through a double-click of the executable or the shortcut (launchpad), you need to set the environment variable for Finder-launched applications. For that purpose, set in the `~/.bash_profile`:
```
export MATLABPATH=<some-path>
launchctl setenv MATLABPATH $MATLABPATH
```
The second command sets the environment variable for the Launchpad or Finder-launched applications. this requires to open a terminal or run `source ~/bash_profile` from a terminal for the command to be executed prior to run the application from the GUI. The setting is valid until the next PC reboot.


## Matlab startup folder

"By default, the 'userpath' folder is also the startup folder when you start MATLAB by double-clicking either the MATLAB shortcut on Windows systems or the MATLAB application on Mac systems.".
WARNING!!
The "startup folder" is independent from the "Initial Working Folder". When launching Matlab through a double-click on the Matlab application file or a shortcut (typically located in the launchpad), the application is launched from a terminal, from the folder defined by 'userpath' (the "startup folder"), then the current path is changed to the "Initial Working Folder" defined in the [preferences->General->Initial Working folder] menu.

## links:

https://it.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html
https://it.mathworks.com/help/matlab/matlab_env/startup-options.html#brlkmbe-1
https://apple.stackexchange.com/questions/51677/how-to-set-path-for-finder-launched-applications
