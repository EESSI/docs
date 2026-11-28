---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: '

    HMMER is a biological sequence analysis tool that uses profile hidden Markov

    models to search for sequence homologs. HMMER3 is developed and maintained by

    the Eddy/Rivas Laboratory at Harvard University.


    pyhmmer is a Python package, implemented using the Cython language, that

    provides bindings to HMMER3. It directly interacts with the HMMER internals,

    which has the following advantages over CLI wrappers (like hmmer-py)'
  license: Not confirmed
  name: PyHMMER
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
  softwareVersion: '[''0.12.0'']'
  url: https://github.com/althonos/pyhmmer
---
# PyHMMER



HMMER is a biological sequence analysis tool that uses profile hidden Markov
models to search for sequence homologs. HMMER3 is developed and maintained by
the Eddy/Rivas Laboratory at Harvard University.

pyhmmer is a Python package, implemented using the Cython language, that
provides bindings to HMMER3. It directly interacts with the HMMER internals,
which has the following advantages over CLI wrappers (like hmmer-py)

<small>homepage: </small><span class="software-link">[https://github.com/althonos/pyhmmer](https://github.com/althonos/pyhmmer)</span>

## Available installations


|PyHMMER version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|0.12.0|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`PyHMMER/0.12.0-gompi-2025b`|

## Extensions

Overview of extensions included in PyHMMER installations


### pyhmmer


|`pyhmmer` version|PyHMMER modules that include it|
| --- | --- |
|0.12.0|`PyHMMER/0.12.0-gompi-2025b`|