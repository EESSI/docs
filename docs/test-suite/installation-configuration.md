# Installing and configuring the EESSI test suite

This page covers the requirements, installation and configuration of the [EESSI test suite](https://github.com/EESSI/test-suite).



## Requirements { #requirements }

The EESSI test suite requires 

* Python >= 3.7
* [ReFrame](https://reframe-hpc.readthedocs.io) v4.3.3 or newer (ReFrame v4.10 requires Python >= 3.10)
* (optionally) [EasyBuild](https://easybuild.io/)

??? note "(If your system Python version is lower than the minimum required version, click here for some tips)"

    * You can upgrade and manage Python versions using [`pyenv`](https://github.com/pyenv/pyenv?tab=readme-ov-file#installation).
        * For installation follow the documentation in the repository using the link above.
        * Then follow the steps to install a new Python version and further change local paths to the new Python:

                pyenv install <python version number>
                pyenv local <python version number>

    * You can upgrade and manage Python versions using [`uv`](https://docs.astral.sh/uv/guides/install-python/).
    * You can install a more recent version of Python on top of the GCC/GCCcore compiler.
    * You can install a ReFrame module with EasyBuild and a [ReFrame easyconfig](https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/r/ReFrame) containing a more recent Python version.
    * Set RFM_PURGE_ENVIRONMENT=1 if you use Python from a module. The ReFrame easyconfigs automatically do that for you.

??? note "(For more info about the optional EasyBuild requirement, click here)"

    EasyBuild is needed for certain tests (e.g. BLAS) that need to load
    multiple modules together. EasyBuild’s functionality is used in these cases
    to find matching-pairs of modules. If EasyBuild is not available, a warning
    will be printed and the tests requiring this functionality will be skipped.

#### Installing Reframe

General instructions for installing ReFrame are available in the [ReFrame documentation](https://reframe-hpc.readthedocs.io/en/stable/started.html). To check if ReFrame is available, run the `reframe` command:

```bash
reframe --version
```

??? note "(For more details on the ReFrame version requirement, click here)"

    Two important bugs were resolved in ReFrame's CPU autodetect functionality [in version 4.3.3](https://github.com/reframe-hpc/reframe/pull/2978).

    _We strongly recommend you use `ReFrame >= 4.3.3`_.

    If you are using an older version of ReFrame, you may encounter some issues:

    * ReFrame will try to use the parallel launcher command configured for each partition (e.g. `mpirun`) when doing
      the remote autodetect. If there is no system-version of `mpirun` available, that will fail
      (see [ReFrame issue #2926](https://github.com/reframe-hpc/reframe/issues/2926)).
    * CPU autodetection only worked when using a clone of the ReFrame repository, _not_ when it was installed
      with `pip` or `EasyBuild` (as is also the case for the ReFrame shipped with EESSI)
      (see [ReFrame issue #2914](https://github.com/reframe-hpc/reframe/issues/2914)).
  

## Installation { #installation }

To install the EESSI test suite, you can either use `pip` or clone the GitHub repository directly:

#### Using `pip` { #pip-install }

```bash
pip install git+https://github.com/EESSI/test-suite.git
```

#### Cloning the repository

```bash
git clone https://github.com/EESSI/test-suite $HOME/EESSI-test-suite
cd EESSI-test-suite
export PYTHONPATH=$PWD:$PYTHONPATH
```

#### Verify installation

To check whether the EESSI test suite installed correctly,
try importing the `eessi.testsuite` Python package:

```bash
python3 -c 'import eessi.testsuite'
```


## Configuration

Before you can run the EESSI test suite, you need to create a configuration file for ReFrame that is specific to the system on which the tests will be run.

Example configuration files are available in the [`config` subdirectory of the `EESSI/test-suite` GitHub repository](https://github.com/EESSI/test-suite/tree/main/config),
which you can use as a template to create your own.

### Configuring ReFrame environment variables

We recommend setting a couple of `$RFM_*` environment variables to configure ReFrame, to avoid needing to include particular options to the `reframe` command over and over again.

#### ReFrame configuration file (`$RFM_CONFIG_FILES`) { #RFM_CONFIG_FILES }

*(see also [`RFM_CONFIG_FILES` in ReFrame docs](https://reframe-hpc.readthedocs.io/en/stable/manpage.html#envvar-RFM_CONFIG_FILES))*

Define the `$RFM_CONFIG_FILES` environment variable to instruct ReFrame which configuration file to use, for example:

```bash
export RFM_CONFIG_FILES=$HOME/EESSI-test-suite/config/example.py
```

Alternatively, you can use the `--config-file` (or `-C`) `reframe` option.

See the [section on the ReFrame configuration file](ReFrame-configuration-file.md#reframe-config-file) for more information.

#### Search path for tests (`$RFM_CHECK_SEARCH_PATH`)

*(see also [`RFM_CHECK_SEARCH_PATH` in ReFrame docs](https://reframe-hpc.readthedocs.io/en/stable/manpage.html#envvar-RFM_CHECK_SEARCH_PATH))*

Define the `$RFM_CHECK_SEARCH_PATH` environment variable to tell ReFrame which directory to search for tests.

In addition, define `$RFM_CHECK_SEARCH_RECURSIVE` to ensure that ReFrame searches `$RFM_CHECK_SEARCH_PATH` recursively
(i.e. so that also tests in subdirectories are found).

For example:

```bash
export RFM_CHECK_SEARCH_PATH=$HOME/EESSI-test-suite/eessi/testsuite/tests
export RFM_CHECK_SEARCH_RECURSIVE=1
```

Alternatively, you can use the `--checkpath` (or `-c`) and `--recursive` (or `-R`) `reframe` options.

#### ReFrame prefix (`$RFM_PREFIX`) {: #RFM_PREFIX }

*(see also [`RFM_PREFIX` in ReFrame docs](https://reframe-hpc.readthedocs.io/en/stable/manpage.html#envvar-RFM_PREFIX))*

Define the `$RFM_PREFIX` environment variable to tell ReFrame where to store the files it produces. E.g.

```
export RFM_PREFIX=$HOME/reframe_runs
```

This involves:

* test output directories (which contain e.g. the job script, stderr and stdout for each of the test jobs)
* staging directories (unless otherwise specified by `staging`, see below);
* performance logs;

Note that the default is for ReFrame to use the current directory as prefix.
We recommend setting a prefix so that logs are not scattered around and nicely appended for each run.

If our [common logging configuration](ReFrame-configuration-file.md#logging) is used, the regular ReFrame log file will
also end up in the location specified by `$RFM_PREFIX`.

!!! warning

    Using the `--prefix` option in your `reframe` command is *not* equivalent to setting `$RFM_PREFIX`,
    since our [common logging configuration](https://github.com/EESSI/test-suite/blob/main/eessi/testsuite/common_config.py)
    only picks up on the `$RFM_PREFIX` environment variable to determine the location for the ReFrame log file.

#### Enabling GPU tests when submitting from a CPU-only node

By default, the test suite checks the currently available modules to determine which tests to run, and EESSI makes modules available based on the architecture of the host. So, if you run the `reframe` command on a host without a GPU, the GPU modules will not be available, and no tests will be generated for them, even if your ReFrame configuration file contains a GPU partition.

To make sure the test suite can 'see' the GPU modules, set `EESSI_ACCELERATOR_TARGET_OVERRIDE` in the [`env_vars`](https://reframe-hpc.readthedocs.io/en/stable/config_reference.html#config.systems.partitions.env_vars) of the GPU partition in your [ReFrame configuration file](ReFrame-configuration-file.md#partitions). For example, for a partition with NVIDIA H100 GPUs (compute capability 9.0):

```python
'partitions': [
    {
        'name': 'gpu_partition',
        'env_vars': [
            ['EESSI_ACCELERATOR_TARGET_OVERRIDE', 'accel/nvidia/cc90'],
        ],
        ...
    },
]
```

We recommend against setting this variable in your shell before running `reframe`, as it would then apply to all partitions. ReFrame sets the `env_vars` of a partition before loading the EESSI module, both when checking which modules are available and in the job script.

To check that the GPU tests are found, list them with, for example:

```bash
reframe --system=example:gpu_partition -n 'LAMMPS_lj.*gpu' -t 1_node --list
```

Listing the tests only requires that the GPU modules are available, but ReFrame also loads them on the submit host when it generates the job scripts. EESSI refuses to load GPU modules if it cannot find the GPU driver library (`libcuda.so`) on the host. If that is the case on your submit host, set `EESSI_OVERRIDE_GPU_CHECK` in your shell to skip this check when running the tests:

```bash
export EESSI_OVERRIDE_GPU_CHECK=1
reframe --system=example:gpu_partition -n 'LAMMPS_lj.*gpu' -t 1_node --run
```

We recommend _not_ setting `EESSI_OVERRIDE_GPU_CHECK` in the `env_vars` of the partition, since that would also disable the check inside the jobs. If your jobs inherit the submission environment, add `'unset EESSI_OVERRIDE_GPU_CHECK'` to the `prepare_cmds` of the partition to keep the check active there.
