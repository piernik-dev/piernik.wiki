**If the code crashes suddenly without good reason, the backtrace is weird, you try to debug it but nothing makes sense, it may be a problem with MPI library**

# General issues with common MPI libraries

* OpenMPI – usually works well unless you want to use `valgrind`. Valgrind most likely will report a ton of errors making it extremely hard to find any issues in the code.
* MPICH – apparently quite strictly written and thus very useful with `valgrind`. Unfortunately often has issues, especially with `mpi_f08` interface.

# Linux distributions, library versions

Let's collect some observations here.

distro | compiler| MPI | notes
--- | --- | --- | ---
Fedora 37 | gfortran 12.3.1 | openmpi-4.1.4-6.fc37 | OK.
  |  | mpich-4.0.2-4.fc37 | Crashing on some problems / configurations (e.g. SIGABRT in `call MPI_Comm_dup`)
  | ifx 2024.2.0 20240602 | intel-oneapi-mpi-2021.13-2021.13.0-718 | Crashing.
Fedora 40 | gfortran 14.1.1 | openmpi-5.0.2-2.fc40 | Works only for some configurations. It cannot grind the standard benchmarking set (crashing a lot on strong scaling, required weird patch to dot.F90 or limiting to `-O1` optimization level).
  |   | mpich-4.1.2-14.fc40 | Doesn't work, even single thread doesn't run.