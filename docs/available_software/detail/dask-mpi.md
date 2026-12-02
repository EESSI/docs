---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'The Dask-MPI project makes it easy to deploy Dask from within

    an existing MPI environment, such as one created with the common MPI

    command-line launchers mpirun or mpiexec. Such environments are commonly found

    in high performance supercomputers, academic research institutions, and other

    clusters where MPI has already been installed.


    Dask-MPI provides two convenient interfaces to launch Dask, either from within

    a batch script or directly from the command-line.'
  license: Not confirmed
  name: dask-mpi
  offers:
    '@type': Offer
    price: 0
  operatingSystem: LINUX
  review:
    '@type': Review
    author:
      '@type': Organization
      name: EESSI
    reviewBody: Application has been successfully made available on all architectures
      supported by EESSI
    reviewRating:
      '@type': Rating
      ratingValue: 5
  softwareRequirements: See https://www.eessi.io/docs/ for how to make EESSI available
    on your system
  softwareVersion: '[''2025.10.0'']'
  url: https://mpi.dask.org/en/latest/
---
# dask-mpi


The Dask-MPI project makes it easy to deploy Dask from within
an existing MPI environment, such as one created with the common MPI
command-line launchers mpirun or mpiexec. Such environments are commonly found
in high performance supercomputers, academic research institutions, and other
clusters where MPI has already been installed.

Dask-MPI provides two convenient interfaces to launch Dask, either from within
a batch script or directly from the command-line.

<small>homepage: </small><span class="software-link">[https://mpi.dask.org/en/latest/](https://mpi.dask.org/en/latest/)</span>

## Available installations


|dask-mpi version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|2025.10.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`dask-mpi/2025.10.0-foss-2025b`|

## Extensions

Overview of extensions included in dask-mpi installations


### dask-mpi


|`dask-mpi` version|dask-mpi modules that include it|
| --- | --- |
|2025.10.0|`dask-mpi/2025.10.0-foss-2025b`|