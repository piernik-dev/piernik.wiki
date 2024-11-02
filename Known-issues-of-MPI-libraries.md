**If the code crashes suddenly without good reason, the backtrace is weird, you try to debug it but nothing makes sense, it may be a problem with MPI library**

# General issues with common MPI libraries

* OpenMPI – usually works well unless you want to use `valgrind`. Valgrind most likely will report a ton of errors making it extremely hard to find any issues in the code.
    * OpenMPI-2.1.1 – Fails to complete MPI_Waitall when there are few thousands of messages. To reproduce, compile the [MPI fat ring test](https://github.com/piernik-dev/piernik/blob/master/compilers/tests/mpi_fat_ring_test.F90) and run it in parallel.
    * OpenMPI-5.0.5 – May fail to complete MPI_Waitall with a few thousands of messages per MPI rank on a test that works with OpenMPI-4.1.6 and MPICH 4.x. Feel free to try to reproduce that using the `sedov` problem on my branch [OpenMPI5_deadlock](https://github.com/gawrysz/piernik/tree/OpenMPI5_deadlock). Unfortunately I don't see how to make it smaller to file a bug report. 
* MPICH – apparently quite strictly written and thus very useful with `valgrind`. Unfortunately some releases have issues, especially with `mpi_f08` interface.

# Linux distributions, library versions

Let's collect some observations here.

distro | compiler| MPI | notes
--- | --- | --- | ---
Fedora 37 | gfortran 12.3.1 | openmpi-4.1.4-6.fc37 | OK.
  |  | mpich-4.0.2-4.fc37 | Crashing on some problems / configurations (e.g. SIGABRT in `call MPI_Comm_dup`)
  | ifx 2025.0.0 20241008 | intel-oneapi-mpi 2021.14 Build 20240911 | Some unresolved problems with compiler. MPI seems to work correctly.
Fedora 40 | gfortran 14.1.1 | openmpi-5.0.2-2.fc40 | Works only for some configurations. It cannot grind the standard benchmarking set (crashing a lot on strong scaling, required weird patch to dot.F90 or limiting to `-O1` optimization level). Seem to be a problem related to the compiler's optimization switches, however none of the switches implied by `-O2` and listed by `gfortran -Q --help=optimizers -O2` seem to be related to it. Are there some hidden options in gcc?
  |   | mpich-4.1.2-14.fc40 | Doesn't work, even single thread doesn't run.
  | gfortran 14.2.1 | openmpi-5.0.2-2.fc40 or mpich-4.1.2-14.fc40 | (same as gfortran 14.1.1 with openmpi-5.0.2-2.fc40)
Arch | gfortran 14.1.1 | openmpi-5.0.4 | Same problems like on Fedora 40 with gfortran 14.1.1 
  | gfortran 14.2.1 | openmpi-5.0.5 | (same as above)
  | gfortran 14.1.1 | openmpi-4.1.6 (compiled by the user) | OK