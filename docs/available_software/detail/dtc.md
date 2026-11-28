---
json_ld:
  '@context': https://schema.org
  '@type': SoftwareApplication
  applicationCategory: DeveloperApplication
  description: 'The Device Tree Compiler (dtc) toolchain for working with device tree
    source and binary files and

    also libfdt, a utility library for reading and manipulating the binary format.'
  license: Not confirmed
  name: dtc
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
  softwareVersion: '[''1.7.2'']'
  url: https://github.com/dgibson/dtc
---
# dtc


The Device Tree Compiler (dtc) toolchain for working with device tree source and binary files and
also libfdt, a utility library for reading and manipulating the binary format.

<small>homepage: </small><span class="software-link">[https://github.com/dgibson/dtc](https://github.com/dgibson/dtc)</span>

## Available installations


|dtc version|Supported CPU targets|Supported GPU targets|EESSI version|Module|
| --- | --- | --- | --- | --- |
|1.7.2|`generic`: `aarch64`, `x86_64`<br/><span class="software-cpu-arm">Arm</span>: `a64fx`, `neoverse_n1`, `neoverse_v1`, `nvidia/grace`<br/><span class="software-cpu-amd">AMD</span>: `zen2`, `zen3`, `zen4`, `zen5`<br/><span class="software-cpu-intel">Intel</span>: `haswell`, `skylake_avx512`, `sapphirerapids`, `icelake`, `cascadelake`<br/>|*(none)*|<span class="software-eessi-version-202506">2025.06</span>|`dtc/1.7.2-GCCcore-14.3.0`|