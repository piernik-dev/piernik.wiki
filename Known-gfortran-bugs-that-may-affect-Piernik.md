**No computer program is bug-free, so are the compilers.**

# Bugs related to optimisation level

Ideally, the result of computation should not depend on optimisation flags used at compile time. Practically, as certain optimisations may change the order of arithmetical operations on floating-point valuses, the result may differ slightly. Sometimes the difference is huge or even catastrophic.

Some changes in code behavior may also happen when one changes the compiler version.

## Detecting which flags affect the outcome

Most often we just specify `-O3` or `-O2` without thinking much about what these options imply. If the code behavior depends on optimisation level, usually it is quite safe to to reduce it to `-O1` and check whether the problem persists. If reducing optimisation level solves the problem it may be worth trying which optimisations are the risky ones.

To find out detailed list of optimisation flags for e.g. `-O2` one may use a call `gfortran -Q -O2 --help=optimizers`. Then one may execute similar call for `-O1` and compare the outputs. There may be plenty of options differing consecutive optimisation levels but usually only one is _guilty_. You may add them all together with known, safe optimisation level to the `Makefile` inside the object directory of your setup and now bisection strategy is your best friend. After few recompilations you may find which `-f<option>` has to be replaced by `-fno-<option>`.

## Known problems with `gfortran 10.x` and newer

### `-ftree-pre`

Slight problem occured inside `dot` module, when `piernik` was run through `mpirun`. Due to wrong evaluation of some expression an optimized routine was disabled (`internal_boundaries_MPI_merged`) in favor of more primitive one (`internal_boundaries_MPI_1by1`). Results remained unaffected. Reducing to `-O1` or enabling `-fcheck=bounds` suppressed the problem (correct routine was called).

First identified in a side branch [#397](../issues/397) (togeher with extra debug code that show where the weird things happen). Any setup that uses blocky decomposition may be affected (e.g. default `maclaurin`). Optimisation level `-O3` with `-fno-tree-pre` seems to work correctly here.

### `-finline-small-functions`

Severe problem occured during debugging of CRESP branches. Piernik compiled with `gfortran 10.2` and default options did not reach convergence during initialisation and failed catastrophically.

First diagnosed for `mcrtest` problem at [7fa5a948a](../tree/7fa5a948ab804e354fde459828bb6d2f34f3f985). Optimisation level `-O3` with `-fno-inline-small-functions` seems to work correctly here.

### `-fexpensive-optimizations`

When the compiler complains about the statement `where (this%has_dir(:))` in `domain.F90` triggered by `-Wmaybe-uninitialized` one may try to reduce optimisation level and recompile with `-O1`. If the problem disappears then adding `-fno-expensive-optimizations` most likely will solve the problem with spurious warning.

This one is harmless and a bit tricky. At least I wasn't able to get the warning with `-O1` and all known flags implied by `-O2`. The flag `-fno-expensive-optimizations` was added to some compiler configurations in PR [#567](../issues/567) as a default.

### `-fipa-cp-clone`

This one is implied by `-O3` and may cause the compiler to complain about some statement in `initionized` triggered by `-Wmaybe-uninitialized` (similar to `-fexpensive-optimizations` above). Also fixed in PR [#567](../issues/567) by adding `-fno-ipa-cp-clone` to defaults.

## Known problems with `gfortran 16.1.1 20260501`

On Fedora 44 it started to produce wrong code for `array4d_span_one_var_ijkse` function causing SIGSEGV in several CI targets (`IOv2`, `Jeans`, `3body`, all golds). Apparently the `-fcheck=bounds` is responsible for producing the faulty code. This option is useful for developing and debugging and all runtime checks should be disabled for production runs.

Disappeared in `gfortran 16.1.1 20260515`.