### Dependencies

[OpenModelica](https://github.com/OpenModelica/OpenModelica) is an open-source Modelica-based modeling and simulation environment intended for industrial and academic usage.

Installed extras:
- lpsolve
- omniORB (optional; CORBA is used by OMOptim)
- OpenSceneGraph
- Qt5 or Qt4, Webkit, QtOpenGL
- Sundials (optional; adds more numerical solvers to the simulation runtime)

Extras actually native on Macos:
- Lapack/BLAS (Accelerate Umbrella Framework: https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man7/LAPACK.7.html --> **Accelerate Umbrella Framework**)

Extras to be installed:
- hwloc (optional; queries the number of hardware CPU cores instead of logical CPU cores)
- libhdf5 ("hdf5" on brew: optional part of the MSL tables library supported by few other Modelica tools, so it does not do much)
- libexpat ("expat" on brew: it's actually included in the FMIL sources which are included... but we do not compile those and it's better to use the OS-provided dynamically linked version)
- ncurses, readline (optional, used by OMShell-terminal)
